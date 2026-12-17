# MazeBank - Backend

API HTTP do MazeBank construída com Node.js, Express 5 e TypeScript. A persistência usa PostgreSQL 17 e Prisma ORM, com autenticação por JWT em cookie HTTP-only.

## Arquitetura

```text
Express route
  -> Middleware (autenticação/validação)
  -> Controller
  -> Service
  -> Repository
  -> Prisma/PostgreSQL
```

- `routes/`: define os endpoints e a ordem dos middlewares.
- `middlewares/`: valida dados com Zod e autentica o cookie JWT.
- `controllers/`: coordena entrada, saída HTTP e notificações WebSocket.
- `services/`: aplica regras como saldo suficiente, limite de cartão e criação de faturas.
- `repositories/`: acessa o banco por Prisma ou pelo pool `pg`.
- `errors/`: define `AppError` e erros específicos de validação.
- `realtime.ts`: mantém conexões WebSocket por usuário.

O tratamento centralizado em `middlewares/erroHandler.ts` converte `AppError` em respostas HTTP com `statusCode`, `message` e, quando existe, `field`. Erros não classificados são registrados no servidor e devolvem status `500`.

## Scripts

| Comando | Função |
|---|---|
| `npm run dev` | Inicia `server.ts` com Nodemon e TSX |
| `npm test` | Executa os testes Vitest |
| `npm run db:generate` | Gera o Prisma Client |
| `npm run db:migrate` | Executa `prisma migrate dev` |

Não existe script de build ou script de início de produção no `package.json`.

## Variáveis de ambiente

| Variável | Uso confirmado |
|---|---|
| `DB_HOST` | Host PostgreSQL |
| `DB_PORT` | Porta PostgreSQL; padrão `5432` |
| `DB_DATABASE` | Nome do banco |
| `DB_USER` | Usuário PostgreSQL |
| `DB_PASSWORD` | Senha PostgreSQL |
| `JWT_SECRET` | Assinatura e verificação dos JWTs |
| `PORT` | Porta HTTP; padrão `3000` |
| `NODE_ENV` | Define cookies seguros em produção |
| `RENDER` | Também ativa o comportamento de cookie de produção |
| `FRONTEND_URLS` | Lista de origens CORS/WebSocket separadas por vírgula |
| `FRONTEND_URL` | Origem alternativa quando `FRONTEND_URLS` não existe |
| `WS_ALLOWED_ORIGINS` | Origens adicionais permitidas exclusivamente pelo WebSocket |

O backend carrega o `.env` na raiz do repositório. Não confirmei nenhuma variável `DATABASE_URL` utilizada pela configuração efetiva: a conexão é montada a partir das cinco variáveis `DB_*`.

## Banco de dados

### Entidades

```mermaid
erDiagram
  USER ||--o{ TRANSACTION : envia
  USER ||--o{ TRANSACTION : recebe
  USER ||--o{ CREDIT_CARD : possui
  USER ||--o{ BILL : possui
  USER ||--o{ INVOICE : possui
  CREDIT_CARD o{--o{ BILL : referencia
  CREDIT_CARD ||--o{ INVOICE : referencia

  USER {
    uuid id PK
    text name
    text email UK
    text cpf UK
    decimal balance
    text password_hash
    datetime created_at
    datetime updated_at
    enum theme
  }
  TRANSACTION {
    uuid id PK
    decimal amount
    text cpf
    datetime created_at
    varchar description
    text type
    uuid sender_id FK
    uuid receiver_id FK
  }
  CREDIT_CARD {
    uuid id_card PK
    varchar name
    text card_number UK
    varchar cvv
    datetime validate_date
    decimal total_limit
    decimal free_limit
    enum status
    boolean main
    int theme
    uuid user_id FK
  }
  BILL {
    uuid bill_id PK
    varchar bill_name
    varchar biller
    varchar description
    datetime due_date
    datetime created_at
    datetime updated_at
    enum status
    decimal value
    uuid user_id FK
    uuid card_id FK
  }
  INVOICE {
    uuid invoice_id PK
    varchar invoice_name
    decimal total_amount
    decimal total_predicted
    decimal total_paid
    datetime due_date
    json itens
    datetime created_at
    datetime updated_at
    enum status
    uuid user_id FK
    uuid card_id FK
  }
```

### Campos e restrições relevantes

- `User.id`, todos os IDs relacionais e IDs de entidades usam UUID.
- `email` e `cpf` de usuários são únicos.
- `cardNumber` é único.
- Saldos e valores monetários usam `Decimal(15,2)` ou `Decimal(10,2)`.
- `Bills.cardId` é opcional; `Invoices.cardId` é obrigatório.
- `Invoices.itens` guarda o detalhamento das contas em JSON.
- Enums:
  - Usuário: `LIGHT`, `DARK`
  - Cartão: `ATIVO`, `BLOQUEADO`
  - Conta: `EM_ABERTO`, `PAGO`, `CANCELADO`, `FATURADO`
  - Fatura: `EM_ABERTO`, `PAGO`, `CANCELADO`

As migrations versionadas ficam em `src/prisma/migrations` e são aplicadas com `npm run db:migrate`.

## Autenticação

O login consulta o usuário pelo e-mail, compara a senha com bcrypt e gera um JWT HS256 válido por 30 minutos:

```text
cookie: __user__token__
payload: sub=<id do usuário>
```

Em produção o cookie usa `Secure` e `SameSite=None`; em desenvolvimento usa `SameSite=Lax`. O middleware `auth` rejeita cookies ausentes, expirados ou inválidos.

O endpoint `/ws` usa o mesmo cookie e verifica a origem da conexão. Após autenticar, associa o socket ao `sub` do usuário e envia apenas eventos `account.updated`. O frontend consulta os dados HTTP quando recebe o evento.

## Isolamento por usuário

O identificador vem do JWT e não de um parâmetro livre na maioria das consultas protegidas. Extrato, cartões, contas, faturas e dados pessoais são filtrados pelo `req.user.userId`. Operações de conta e fatura também verificam o usuário no repositório antes de alterar dados.

Há exceções reais na implementação:

- `POST /api/bills/post` cria uma conta para o CPF informado e não exige sessão.
- `POST /api/money/increment` altera o saldo pelo CPF informado e não exige sessão.

## Endpoints

Todos os endpoints HTTP começam em `/api`, exceto os arquivos do Swagger e o WebSocket.

### Usuários

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/api/register` | Não | Cadastra nome, e-mail, CPF e senha |
| `POST` | `/api/login` | Não | Valida senha e cria o cookie JWT |
| `POST` | `/api/logout` | Não | Limpa o cookie e encerra sockets da sessão |
| `GET` | `/api/me` | Sim | Retorna dados do usuário e últimas atividades |
| `GET` | `/api/me/theme` | Sim | Alterna o tema claro/escuro |

### Transferências

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `GET` | `/api/transaction?page=&limit=` | Sim | Lista extrato paginado enviado ou recebido |
| `GET` | `/api/transaction/:transactionId` | Sim | Detalha transferência do usuário |
| `POST` | `/api/transaction` | Sim | Transfere saldo por CPF |

O extrato usa `page` com mínimo 1 e `limit` de 1 a 100; o padrão é `10`. O payload de transferência contém `cpf`, `amount` e `description` opcional.

### Cartões

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/api/cards` | Sim | Cria cartão; limite é 30% da renda mensal |
| `GET` | `/api/cards` | Sim | Lista cartões do usuário |
| `POST` | `/api/cards/:id/details` | Sim | Revela número e CVV após validar senha |
| `PATCH` | `/api/cards/:id/block` | Sim | Bloqueia cartão após validar senha |
| `PATCH` | `/api/cards/:id/desblock` | Sim | Desbloqueia cartão após validar senha |
| `PATCH` | `/api/cards/:id/main` | Sim | Define o cartão principal |
| `DELETE` | `/api/cards/:id/delete` | Sim | Exclui cartão sem uso após validar senha |

Cartões sem uso são aqueles sem faturas ou contas associadas confirmadas pelo repositório `checkIfCardIsUsed`. O cartão recebe validade artificial cinco anos à frente.

### Contas a pagar

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/api/bills/post` | Não | Cria conta pelo CPF informado |
| `GET` | `/api/bills?page=&limit=` | Sim | Lista contas paginadas do usuário |
| `DELETE` | `/api/bills/:billId/delete` | Sim | Exclui conta paga ou faturada |
| `PATCH` | `/api/bills/cards/:cardId/bills/:billId` | Sim | Paga conta usando limite do cartão |
| `PATCH` | `/api/bills/:billId` | Sim | Paga conta com saldo da conta |

O payload de criação contém `billName`, `biller`, `description`, `dueDate` no formato `AAAA-MM-DD`, `value` e `cpf`. Pagamentos confirmados exigem a senha no corpo.

Pagamentos com cartão e com saldo usam transações Prisma. A implementação impede pagamento repetido de contas já pagas e valida saldo/limite antes da atualização.

### Faturas simuladas

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/api/invoices/:cardId` | Sim | Cria fatura com contas pagas no cartão |
| `GET` | `/api/invoices?page=&limit=&cardId=` | Sim | Lista faturas paginadas, opcionalmente por cartão |
| `DELETE` | `/api/invoices/:invoiceId/delete` | Sim | Exclui fatura não aberta |
| `PATCH` | `/api/invoices/invoice/:invoiceId/payment` | Sim | Paga parcial ou integralmente com saldo |

Na criação, contas pagas do usuário vinculadas ao cartão tornam-se `FATURADO` e passam a compor o JSON da fatura. O vencimento artificial é calculado para um mês à frente.

### Operação auxiliar

| Método | Rota | Autenticação | Finalidade |
|---|---|---|---|
| `POST` | `/api/money/increment` | Não | Adiciona saldo diretamente pelo CPF |

Esse endpoint existe como recurso de simulação. Ele não representa depósito bancário real.

## Paginação

As consultas de extrato, contas e faturas aceitam `page` e `limit`. Páginas são normalizadas para valores mínimos de 1 e o limite máximo é 100. A resposta contém `data` e `meta` com `page`, `limit`, `totalItems`, `totalPages`, `hasNextPage` e `hasPrevPage`.

## Documentação interativa

Com o servidor ativo, a documentação Swagger fica em `/api/docs`.

## Execução local

```bash
cd BackEnd
npm ci
npm run db:generate
npm run db:migrate
npm run dev
```

Pré-requisitos:

- Node.js 26
- PostgreSQL disponível
- `.env` na raiz do repositório

Exemplo seguro de configuração:

```env
DB_HOST=localhost
DB_PORT=5432
DB_DATABASE=mazebank
DB_USER=mazebank
DB_PASSWORD=altere_esta_senha
JWT_SECRET=gere_um_segredo_longo
PORT=3000
FRONTEND_URLS=http://localhost:5173
NODE_ENV=development
```

## Testes e CI

Os testes Vitest atuais cobrem utilitários de geração de cartões e a validação de origens WebSocket. O CI também executa `npx tsc --noEmit` e constrói o Docker da API.
