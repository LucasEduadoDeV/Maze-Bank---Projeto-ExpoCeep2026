# MazeBank

MazeBank é uma aplicação bancária acadêmica desenvolvida individualmente para apresentação na EXPOCEEP. O projeto simula operações de conta, cartões, transferências, contas a pagar e faturas em um ambiente controlado; não representa uma instituição financeira real nem executa movimentações bancárias reais.

O repositório é composto por uma API HTTP em Node.js/Express e uma interface web em React. A autenticação é realizada por JWT armazenado em cookie HTTP-only e as operações são persistidas em PostgreSQL por meio do Prisma ORM.

## Funcionalidades

- Cadastro e login de usuários.
- Consulta de saldo e das três últimas atividades da conta.
- Tema claro ou escuro persistido por usuário.
- Transferências entre usuários por CPF.
- Extrato paginado e detalhe de cada transferência.
- Emissão de cartões simulados com número, CVV, validade, limite e tema.
- Revelação de dados sensíveis mediante confirmação da senha.
- Bloqueio, desbloqueio, exclusão e definição de cartão principal.
- Cadastro e pagamento de contas com saldo da conta ou limite do cartão.
- Criação de faturas a partir das contas pagas em um cartão.
- Pagamento parcial ou integral de faturas com saldo da conta.
- Atualização da interface em tempo real por WebSocket após mudanças relevantes na conta.

As faturas, limites, cartões e operações financeiras são recursos simulados.

## Tecnologias utilizadas

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router DOM, Lucide React |
| Backend | Node.js, Express 5, TypeScript, Zod |
| Banco de dados | PostgreSQL 17, Prisma ORM, adapter `pg` |
| Segurança | bcrypt, JSON Web Token, cookies HTTP-only |
| Tempo real | WebSocket (`ws`) |
| Documentação da API | Swagger UI/Swagger JSDoc |
| Testes | Vitest |
| Empacotamento | Docker e Docker Compose |

## Arquitetura do backend

O backend segue uma organização em camadas:

```text
HTTP Route
  -> Middleware de validação/autenticação
  -> Controller
  -> Service
  -> Repository
  -> PostgreSQL via Prisma
```

- **Routes** associam métodos e caminhos aos middlewares e controllers.
- **Middlewares** validam entrada com Zod e verificam o cookie JWT.
- **Controllers** coordenam requisições, respostas HTTP e notificações em tempo real.
- **Services** concentram regras de negócio e validações que dependem de outros dados.
- **Repositories** executam persistência com Prisma e PostgreSQL.
- **Middlewares centralizam erros** por meio de `AppError` e classes de erro específicas.

Detalhes completos estão em [`BackEnd/README.md`](./BackEnd/README.md).

## Modelagem do banco de dados

O Prisma define cinco entidades principais:

- `User`: dados cadastrais, CPF, senha criptografada, saldo, tema e relacionamentos.
- `Transaction`: registro da transferência entre remetente e destinatário.
- `CreditCards`: cartão, número, CVV, validade, limites, status, tema e titular.
- `Bills`: conta a pagar vinculada ao usuário e opcionalmente a um cartão.
- `Invoices`: fatura vinculada ao usuário e a um cartão, com itens armazenados em JSON.

Enums principais: `UserThemes`, `StatusCartao`, `StatusBill` e `StatusInvoice`.

As tabelas físicas são `users`, `transactions`, `cards`, `bills` e `invoices`. E-mail e CPF de usuário, além do número do cartão, são únicos. Migrations versionadas ficam em `BackEnd/src/prisma/migrations`.

## Estrutura de diretórios

```text
.
├── BackEnd/
│   ├── server.ts
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── errors/
│       ├── middlewares/
│       ├── prisma/
│       ├── repositories/
│       ├── routes/
│       ├── services/
│       ├── tests/
│       └── utils/
├── FrontEnd/react/
│   └── src/
│       ├── services/
│       └── páginas e estilos React
├── docker-compose.yml
└── .github/workflows/backend-ci.yml
```

## Autenticação e segurança

O login gera um JWT com validade de 30 minutos, assinado com `JWT_SECRET` e associado ao subject `sub` do usuário. O token é gravado no cookie `__user__token__`, com `httpOnly`, `path=/`, `Secure` e `SameSite=None` em produção, ou `SameSite=Lax` fora de produção.

Rotas protegidas usam o middleware `auth`, que valida o cookie com o algoritmo HS256 e coloca o identificador autenticado em `req.user.userId`. Repositórios de cartões, faturas, extrato e dados pessoais filtram registros pelo usuário autenticado.

Senhas são armazenadas como hashes bcrypt. Operações sensíveis, como revelar dados do cartão, bloquear/desbloquear cartão, excluir cartão e pagar contas ou faturas, solicitam confirmação da senha.

Dois pontos de implementação merecem atenção:

- `POST /api/bills/post` não utiliza o middleware `auth`.
- `POST /api/money/increment` não utiliza autenticação e recebe CPF e valor no corpo da requisição.

## Instalação e execução

### Pré-requisitos

- Node.js 26.x
- npm
- PostgreSQL 17 ou Docker

### Instalação com Docker

Na raiz do repositório, crie um arquivo `.env` com:

```env
DB_HOST=database
DB_PORT=5432
DB_DATABASE=mazebank
DB_USER=mazebank
DB_PASSWORD=altere_esta_senha
JWT_SECRET=gere_um_segredo_longo
NODE_ENV=production
FRONTEND_URLS=http://localhost:5173
VITE_API_URL=http://localhost:3000
PORT=3000
```

Depois execute:

```bash
docker compose up --build
```

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:3000`
- Swagger: `http://localhost:3000/api/docs`

O Docker do backend gera o Prisma Client durante a construção e inicia o servidor com `npm run dev`. Execute migrations separadamente ou configure o banco antes da primeira inicialização:

```bash
cd BackEnd
npm ci
npm run db:migrate
npm run dev
```

### Execução sem Docker

Na raiz, configure o arquivo `.env` descrito acima. Para PostgreSQL local, use `DB_HOST=localhost` e a porta real da instância.

Instale e execute o backend:

```bash
cd BackEnd
npm ci
npm run db:generate
npm run db:migrate
npm run dev
```

Instale e execute o frontend em outro terminal:

```bash
cd FrontEnd/react
npm ci
npm run dev
```

Para o frontend acessar o backend local, defina `VITE_API_URL=http://localhost:3000`.

## Testes

No backend:

```bash
cd BackEnd
npm test
npx tsc --noEmit
```

A suíte atual usa Vitest e cobre utilitários de cartão e validação de origens WebSocket. Não há declaração de cobertura de testes no projeto.

No frontend:

```bash
cd FrontEnd/react
npm run build
npm run lint
```

## CI e deploy

O workflow `.github/workflows/backend-ci.yml` é executado para pushes na branch `master`. Ele valida dependências, testes e tipos do backend, constrói a imagem Docker do backend e compila o frontend. Quando essas etapas passam, publica imagens no Docker Hub usando `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`.

O backend possui Dockerfile próprio e porta `3000` exposta. O frontend possui Dockerfile próprio, executando Vite na porta `5173`. A aplicação foi publicada anteriormente em serviços compatíveis com Docker/Render, mas a infraestrutura externa não deve ser considerada parte do código-fonte.

## Documentação complementar

- [`BackEnd/README.md`](./BackEnd/README.md): arquitetura, banco de dados e API.
- [`FrontEnd/react/README.md`](./FrontEnd/react/README.md): interface, rotas, estado e execução do frontend.
