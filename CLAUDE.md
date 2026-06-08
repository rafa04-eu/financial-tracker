# Rastreador de Finanças — Guia de Construção

> Documento-guia. Aqui está **a descrição da aplicação** e o **passo a passo detalhado** para construí-la.
> Este arquivo é apenas o roteiro escrito — nenhuma pasta ou arquivo da aplicação foi criado.

---

## 1. Descrição da aplicação

Aplicação **web** para rastreamento de finanças pessoais. O usuário cadastra **receitas**, **despesas**, **categorias** e **metas**. A partir desses dados, o sistema apresenta:

- **Gráficos** (pizza/barras/linha) por categoria e por período;
- **Saldo mensal** (receitas − despesas do mês);
- **Maiores gastos** (ranking de despesas);
- **Evolução financeira** (linha do tempo de saldo/patrimônio).

Além disso, a aplicação **gera relatórios em PDF** sob demanda. Como a geração de PDF pode demorar, ela roda em **segundo plano (assíncrona)**, exibindo um **status de processamento** (na fila → processando → concluído → falhou). Ao concluir, o usuário recebe uma **notificação** dentro do sistema e/ou por **e-mail** (e, opcionalmente, por mensagem — WhatsApp/SMS).

### Resumo de responsabilidades

**Front-end**
- Interação do usuário (cadastros, filtros, login/cadastro).
- Dashboard detalhado com gráficos e relatórios.

**Back-end**
- Autenticação.
- Banco de dados.
- Geração de PDFs.
- Status de processamento (fila de tarefas) + envio de notificações.

---

## 2. Stack recomendada

Você pode trocar por tecnologias equivalentes, mas este guia assume:

| Camada | Tecnologia sugerida | Alternativas |
|---|---|---|
| Front-end | React + Vite + TypeScript | Next.js, Vue |
| Estilo/UI | Tailwind CSS (+ shadcn/ui) | MUI, Chakra |
| Gráficos | Recharts | Chart.js, ApexCharts |
| Formulários/validação | React Hook Form + Zod | Formik + Yup |
| Requisições/estado de dados | TanStack Query (React Query) | SWR, Redux Toolkit Query |
| Back-end | Node.js + Express + TypeScript | NestJS, FastAPI (Python) |
| Banco de dados | PostgreSQL | MySQL, MongoDB |
| ORM | Prisma | TypeORM, Drizzle, Sequelize |
| Autenticação | JWT (access + refresh) + bcrypt | Sessões + cookie, Auth0 |
| Geração de PDF | Puppeteer (HTML→PDF) ou PDFKit | pdfmake, wkhtmltopdf |
| Fila / status assíncrono | BullMQ + Redis | Agenda, RabbitMQ, Celery |
| E-mail | Nodemailer (SMTP) | SendGrid, Resend, Mailgun |
| Mensagem (opcional) | Twilio (WhatsApp/SMS) | Zenvia, Meta WhatsApp API |

---

## 3. Pré-requisitos (instalar antes de começar)

1. **Node.js** (versão LTS) e o gerenciador **npm** (ou pnpm/yarn).
2. **Git** para versionamento.
3. **PostgreSQL** instalado localmente **ou** via Docker.
4. **Redis** (necessário para a fila de PDFs) — local ou via Docker.
5. **Docker Desktop** (opcional, mas recomendado para subir Postgres + Redis rapidamente).
6. Uma conta de **e-mail SMTP** de teste (ex.: Mailtrap/Ethereal para desenvolvimento) e, se for usar mensagem, uma conta **Twilio**.
7. Editor de código (VS Code) + extensões: ESLint, Prettier, Prisma.

---

## 4. Passo a passo detalhado

### Etapa 0 — Planejamento e modelagem de dados

1. **Liste as entidades** e seus relacionamentos:
   - `Usuario` (id, nome, email, senha_hash, criado_em).
   - `Categoria` (id, usuario_id, nome, tipo = receita|despesa, cor).
   - `Transacao` (id, usuario_id, categoria_id, tipo = receita|despesa, valor, descricao, data).
   - `Meta` (id, usuario_id, titulo, valor_alvo, valor_atual, prazo, status).
   - `Relatorio` (id, usuario_id, periodo_inicio, periodo_fim, status = na_fila|processando|concluido|falhou, arquivo_url, criado_em, concluido_em).
   - `Notificacao` (id, usuario_id, tipo = sistema|email|mensagem, titulo, mensagem, lida, criado_em).
2. **Defina as regras de negócio**:
   - Saldo mensal = soma(receitas do mês) − soma(despesas do mês).
   - Maiores gastos = despesas agrupadas por categoria, ordenadas desc.
   - Evolução = saldo acumulado por mês ao longo do tempo.
   - Cada usuário só enxerga os próprios dados (isolamento por `usuario_id`).
3. **Desenhe as telas** (rascunho/wireframe): Login, Cadastro, Dashboard, Transações, Categorias, Metas, Relatórios, Notificações.
4. **Defina o contrato da API** (lista de endpoints — ver Etapa 2.5). Documentar em um esboço simples ou OpenAPI/Swagger.

---

### Etapa 1 — Estrutura geral do projeto

1. Decida o formato do repositório:
   - **Monorepo** (uma pasta `backend/` e uma `frontend/`), ou
   - **Dois repositórios separados**.
2. Inicialize o controle de versão (`git`) e crie um `.gitignore` adequado (ignorar `node_modules`, `.env`, builds, PDFs gerados).
3. Configure **variáveis de ambiente** desde o início (arquivo `.env`): URL do banco, segredo JWT, credenciais SMTP, URL do Redis, credenciais Twilio, porta do servidor.

---

### Etapa 2 — Back-end

#### 2.1 Configuração base
1. Inicialize o projeto Node com TypeScript (`npm init`, instalar `typescript`, `ts-node`, `@types/node`, configurar `tsconfig.json`).
2. Instale o framework web (Express) e middlewares essenciais: CORS, parser de JSON, `helmet` (segurança), logger (`morgan`/`pino`), e tratamento global de erros.
3. Estruture as camadas: **rotas → controladores → serviços → repositório (ORM)**. Isso facilita testes e manutenção.

#### 2.2 Banco de dados
1. Suba o **PostgreSQL** (Docker recomendado).
2. Configure o **Prisma**: inicialize, defina os *models* (as entidades da Etapa 0) no `schema.prisma`.
3. Rode a **primeira migração** para criar as tabelas.
4. (Opcional) Crie um *seed* com dados de exemplo (categorias padrão, algumas transações) para testar.

#### 2.3 Autenticação
1. **Cadastro**: receber email + senha, validar, gerar **hash** com `bcrypt`, salvar usuário.
2. **Login**: validar credenciais, gerar **JWT de acesso** (curto) e **refresh token** (longo).
3. Criar **middleware de autenticação** que valida o token em rotas protegidas e injeta o `usuario_id` na requisição.
4. Implementar **logout** e **renovação de token** (refresh).
5. Garantir que **toda consulta filtre por `usuario_id`** (segurança/isolamento de dados).

#### 2.4 CRUDs principais
Para cada entidade — **Categorias, Transações (receitas/despesas), Metas** — implemente:
1. **Criar** (POST) com validação dos dados de entrada.
2. **Listar** (GET) com **filtros** (período, tipo, categoria) e **paginação**.
3. **Detalhar** (GET por id).
4. **Atualizar** (PUT/PATCH).
5. **Remover** (DELETE).

#### 2.5 Endpoints de análise (dados do dashboard)
Crie endpoints específicos que retornam dados já agregados (evita cálculos pesados no front):
1. `GET /resumo/saldo-mensal?mes=...` → receitas, despesas e saldo do mês.
2. `GET /resumo/maiores-gastos?periodo=...` → ranking de despesas por categoria.
3. `GET /resumo/evolucao?de=...&ate=...` → série temporal de saldo acumulado.
4. `GET /resumo/por-categoria?periodo=...` → totais por categoria (para o gráfico de pizza).
5. `GET /metas/progresso` → progresso de cada meta (valor_atual / valor_alvo).

#### 2.6 Geração de PDF (assíncrona) + status de processamento
1. Configure **Redis** e a fila com **BullMQ**.
2. Crie o endpoint `POST /relatorios` que:
   - cria um registro `Relatorio` com status **`na_fila`**;
   - enfileira uma tarefa de geração;
   - **responde imediatamente** com o `id` do relatório (não espera o PDF ficar pronto).
3. Crie um **worker** (processo separado) que consome a fila e:
   - atualiza status para **`processando`**;
   - busca os dados do período, monta um **HTML/template** do relatório (resumo, gráficos, tabelas);
   - gera o PDF (Puppeteer renderizando o HTML, ou PDFKit montando direto);
   - salva o arquivo (disco local em dev; storage como S3 em produção) e grava `arquivo_url`;
   - atualiza status para **`concluido`** (ou **`falhou`** em caso de erro, registrando o motivo).
4. Endpoints de acompanhamento:
   - `GET /relatorios` → lista relatórios do usuário com seus status.
   - `GET /relatorios/:id` → status atual (front faz *polling* ou usa WebSocket/SSE).
   - `GET /relatorios/:id/download` → baixa o PDF quando `concluido`.

#### 2.7 Notificações
1. Ao concluir (ou falhar) a geração do PDF, o worker dispara a notificação.
2. **Sistema**: cria registro em `Notificacao` (aparece no sininho do front).
3. **E-mail**: envia via Nodemailer/SendGrid com link de download.
4. **Mensagem (opcional)**: envia via Twilio (WhatsApp/SMS).
5. Faça o envio de notificações **também como tarefa na fila** (tolerante a falhas/reenvio).
6. Permita que o usuário escolha **quais canais** quer receber (preferências de notificação).

#### 2.8 Qualidade e segurança do back-end
1. **Validação de entrada** em todos os endpoints (Zod).
2. **Rate limiting** nas rotas de auth.
3. **Tratamento de erros** padronizado (mesmo formato de resposta de erro).
4. **Variáveis sensíveis** só no `.env` (nunca no código).
5. **Testes** dos serviços de cálculo (saldo, agregações) e do fluxo de auth.

---

### Etapa 3 — Front-end

#### 3.1 Configuração base
1. Crie o projeto com **Vite + React + TypeScript**.
2. Configure **Tailwind CSS** (e, se quiser, shadcn/ui para componentes prontos).
3. Configure **TanStack Query** (cache/refetch), **React Hook Form + Zod**, e um cliente HTTP (axios/fetch) com **interceptor** que injeta o token e trata 401 (renovar token/redirecionar para login).
4. Configure **React Router** com **rotas protegidas** (redireciona para login se não autenticado).

#### 3.2 Fluxo de autenticação (interação do usuário)
1. Telas de **Login** e **Cadastro** com validação.
2. Armazenar o token de forma segura e manter o estado de sessão.
3. Botão de **logout** e renovação automática de sessão.

#### 3.3 Cadastros (interação do usuário)
Para **Categorias, Transações e Metas**, crie telas com:
1. **Formulário** de criação/edição (com validação e feedback de erro/sucesso).
2. **Listagem** com filtros (período, tipo, categoria), busca e paginação.
3. Ações de **editar** e **excluir** (com confirmação).

#### 3.4 Dashboard detalhado (gráficos e relatórios)
1. **Cartões de resumo** no topo: total de receitas, total de despesas, **saldo do mês**.
2. **Gráfico de pizza/barras**: gastos por categoria.
3. **Gráfico de linha**: **evolução financeira** ao longo dos meses.
4. **Lista de maiores gastos** (ranking).
5. **Progresso das metas** (barras de progresso).
6. **Filtro de período global** que atualiza todos os gráficos.
7. Cada componente consome os **endpoints de análise** (Etapa 2.5) — não recalcular no front.

#### 3.5 Relatórios em PDF + status
1. Tela de **Relatórios** com botão "Gerar relatório" (escolher período).
2. Ao gerar, chamar `POST /relatorios` e mostrar o item na lista com **status** (na fila/processando/concluído/falhou).
3. Acompanhar o status via **polling** (TanStack Query refetch) ou **SSE/WebSocket**.
4. Quando **concluído**, exibir botão de **download** do PDF.
5. Exibir **mensagem de erro** amigável em caso de falha, com opção de tentar de novo.

#### 3.6 Notificações
1. **Sininho** no cabeçalho com contador de não lidas.
2. Lista de notificações (marcar como lida).
3. Tela de **preferências**: escolher canais (sistema/e-mail/mensagem).

#### 3.7 UX e acessibilidade
1. Estados de **carregando**, **vazio** e **erro** em todas as telas.
2. **Responsividade** (desktop e mobile).
3. Feedback visual em ações (toasts de sucesso/erro).

---

### Etapa 4 — Integração e testes ponta a ponta

1. Rode **back-end, worker, banco, Redis e front-end** simultaneamente.
2. Teste o fluxo completo: cadastro → login → criar categorias → lançar receitas/despesas → ver dashboard → gerar relatório → acompanhar status → receber notificação → baixar PDF.
3. Verifique **isolamento de dados** (um usuário não vê dados de outro).
4. Teste cenários de **erro** (token expirado, falha na geração do PDF, e-mail que não envia).
5. Escreva **testes automatizados**: unitários (cálculos), integração (endpoints) e, se possível, E2E (Playwright/Cypress).

---

### Etapa 5 — Deploy (publicação)

1. **Banco e Redis**: serviços gerenciados (ex.: Neon/Supabase para Postgres; Upstash/Redis Cloud para Redis).
2. **Back-end + worker**: hospedar em Render/Railway/Fly.io/VPS (o worker roda como processo separado).
3. **Front-end**: build estático em Vercel/Netlify (ou servir junto do back-end).
4. **Armazenamento de PDFs**: usar S3 (ou compatível) em produção em vez do disco local.
5. Configurar **variáveis de ambiente** de produção e **HTTPS**.
6. Configurar **CORS** para o domínio do front-end.
7. Rodar **migrações** do Prisma no ambiente de produção.
8. Adicionar **monitoramento/logs** (Sentry, logs estruturados) e **backup** do banco.

---

## 5. Ordem sugerida de execução (cronograma)

1. Modelagem de dados e contrato da API (Etapa 0).
2. Banco + Prisma + migrações (2.2).
3. Autenticação (2.3).
4. CRUDs (2.4) e endpoints de análise (2.5).
5. Front-end base + auth + cadastros (3.1–3.3).
6. Dashboard com gráficos (3.4).
7. Fila + geração de PDF + status (2.6).
8. Notificações (2.7) + tela de relatórios/notificações no front (3.5–3.6).
9. Testes ponta a ponta (Etapa 4).
10. Deploy (Etapa 5).

---

## 6. Checklist final

- [ ] Usuário consegue se cadastrar e logar com segurança.
- [ ] CRUD de categorias, receitas, despesas e metas funcionando.
- [ ] Dashboard exibe saldo mensal, maiores gastos, gráfico por categoria e evolução.
- [ ] Relatório em PDF é gerado de forma assíncrona com status visível.
- [ ] Usuário recebe notificação (sistema e/ou e-mail e/ou mensagem) ao concluir.
- [ ] Cada usuário vê apenas os próprios dados.
- [ ] Aplicação responsiva e com tratamento de erros.
- [ ] Deploy realizado com variáveis de ambiente seguras.
