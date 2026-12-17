# MazeBank - Frontend

Interface web do MazeBank construída com React 19, TypeScript e Vite. A aplicação oferece landing page, autenticação, visão geral da conta e módulos simulados de cartões, Pix/transferências, contas e faturas.

## Tecnologias

- React 19
- TypeScript
- Vite 8
- React Router DOM 7
- Lucide React
- CSS modular por páginas/componentes
- Fetch API
- WebSocket nativo do navegador

## Funcionalidades da interface

- Landing page pública.
- Cadastro e login.
- Dashboard com saldo, dados da conta e últimas atividades.
- Extrato paginado.
- Detalhe de uma transferência.
- Envio de transferência por CPF.
- Listagem, criação, bloqueio, desbloqueio e exclusão de cartões.
- Cadastro e pagamento de contas.
- Simulação e histórico de faturas.
- Preferência de tema clara/escura.
- Encerramento da sessão.
- Reconexão automática ao WebSocket.

## Rotas

| Rota | Tela |
|---|---|
| `/` | Landing page |
| `/login` | Login |
| `/register` | Cadastro |
| `/dashboard` | Visão geral |
| `/dashboard/statement` | Extrato |
| `/dashboard/cards` | Cartões |
| `/dashboard/pix` | Transferência Pix simulada |
| `/dashboard/bills` | Contas a pagar |
| `/dashboard/pay` | Pagamento da conta selecionada |
| `/dashboard/invoice` | Simulação de fatura |
| `/dashboard/invoices` | Histórico de faturas |
| `/dashboard/profile` | Perfil da conta |
| `/dashboard/settings` | Tema e logout |
| `/dashboard/transfers/:id` | Detalhes da transferência |

`/dashboard/*` é atendido pelo componente principal `App.tsx`, que seleciona a tela pela URL atual. O roteamento requer fallback do servidor para `index.html` em uma publicação estática.

## Comunicação com a API

A URL base é configurada pela variável do Vite:

```env
VITE_API_URL=http://localhost:3000
```

Todas as requisições autenticadas enviam `credentials: 'include'`, permitindo o envio do cookie HTTP-only.

O cliente centraliza as chamadas em `src/services/api.ts`. Os principais grupos são:

- `/api/register`, `/api/login`, `/api/logout`
- `/api/me`
- `/api/transaction`
- `/api/cards`
- `/api/bills`
- `/api/invoices`

## Atualizações em tempo real

Quando está em uma rota `/dashboard`, o frontend abre `VITE_API_URL/ws` como WebSocket. A conexão usa o mesmo cookie da sessão. Ao receber `account.updated`, a página atualiza saldo, cartões e demais dados carregados por HTTP.

Se o socket retornar `4401`, o frontend remove a sessão da interface e redireciona para `/login`. Falhas comuns são reconectadas com intervalo crescente.

## Estrutura relevante

```text
src/
├── App.tsx                 # Navegação, estado da conta e atualizações em tempo real
├── services/api.ts         # Contratos e chamadas HTTP
├── LandingPage.tsx
├── LoginPage.tsx
├── RegisterPage.tsx
├── PayPage.tsx
├── PixPage.tsx
├── CardsPage.tsx
├── BillsPage.tsx
├── InvoiceDetailPage.tsx
├── InvoiceHistoryPage.tsx
├── SimulateInvoicePage.tsx
├── TransferDetailPage.tsx
├── bills.ts
├── invoiceDemo.ts
└── *.css
```

## Execução local

```bash
cd FrontEnd/react
npm ci
npm run dev
```

Por padrão, o Vite usa a porta configurada pelo servidor. Para apontar para o backend:

```env
VITE_API_URL=http://localhost:3000
```

Pré-requisitos:

- Node.js 26
- Backend MazeBank ativo
- Backend configurado para aceitar a origem do frontend via `FRONTEND_URLS`

## Build e lint

```bash
npm run build
npm run lint
```

`npm run build` executa `tsc -b` e gera os arquivos estáticos em `dist` com `vite build`. `npm run preview` inicia uma prévia local dos arquivos construídos.

## Docker

O Dockerfile expõe a porta `5173` e executa:

```bash
npm run dev -- --host 0.0.0.0
```

Na composição Docker da raiz, o frontend é publicado em `http://localhost:5173`.

O `vite.config.ts` também contém proxies para `/api` e `/ws` direcionados ao serviço Docker `backend:3000`. Em execução fora do Docker Compose, use `VITE_API_URL` apontando diretamente para o backend.
