# 🍽️ KinkSist ERP API

API REST para o sistema ERP KinkSist — ramo alimentício.

## Stack

- **Runtime:** Node.js 20+
- **Framework:** Fastify + TypeScript
- **ORM:** Prisma
- **Banco:** PostgreSQL
- **Auth:** JWT + Bcrypt
- **Validação:** Zod
- **Deploy:** Render.com

---

## Pré-requisitos

- Node.js 20+
- PostgreSQL (ou usar o do Render)
- npm ou yarn

---

## Setup Local

### 1. Clone o repositório
```bash
git clone https://github.com/SEU_USUARIO/kinksist-api.git
cd kinksist-api
```

### 2. Instale as dependências
```bash
npm install
```

### 3. Configure as variáveis de ambiente
```bash
cp .env.example .env
```
Edite o arquivo `.env` com suas configurações:
```env
DATABASE_URL="postgresql://user:password@localhost:5432/kinksist"
JWT_SECRET=sua_chave_secreta_minimo_32_caracteres
```

### 4. Gere o Prisma Client
```bash
npm run prisma:generate
```

### 5. Rode as migrations
```bash
npx prisma migrate dev --name init
```

### 6. Popule com dados iniciais
```bash
npm run prisma:seed
```

### 7. Inicie o servidor em desenvolvimento
```bash
npm run dev
```

A API estará rodando em `http://localhost:3000`

---

## Deploy no Render

### Opção A — Via render.yaml (recomendado)
1. Faça push do código para o GitHub
2. No Render, clique em **New → Blueprint**
3. Conecte o repositório — o `render.yaml` faz tudo automaticamente

### Opção B — Manual
1. Crie um **PostgreSQL** no Render e copie a `DATABASE_URL`
2. Crie um **Web Service** apontando para o repositório
3. Configure:
   - **Build Command:** `npm install && npm run prisma:generate && npm run build && npm run prisma:migrate`
   - **Start Command:** `npm start`
4. Adicione as variáveis de ambiente no painel do Render

---

## Endpoints

### Auth
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/v1/auth/login` | Login |
| POST | `/api/v1/auth/register` | Criar usuário (admin) |
| GET | `/api/v1/auth/me` | Usuário logado |
| PUT | `/api/v1/auth/change-password` | Alterar senha |

### Usuários
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/users` | Listar usuários |
| GET | `/api/v1/users/:id` | Buscar usuário |
| PUT | `/api/v1/users/:id` | Atualizar usuário |
| DELETE | `/api/v1/users/:id` | Desativar usuário |

### Fornecedores
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/suppliers` | Listar fornecedores |
| GET | `/api/v1/suppliers/:id` | Buscar fornecedor |
| POST | `/api/v1/suppliers` | Criar fornecedor |
| PUT | `/api/v1/suppliers/:id` | Atualizar fornecedor |
| DELETE | `/api/v1/suppliers/:id` | Desativar fornecedor |

### Clientes
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/customers` | Listar clientes |
| GET | `/api/v1/customers/:id` | Buscar cliente |
| POST | `/api/v1/customers` | Criar cliente |
| PUT | `/api/v1/customers/:id` | Atualizar cliente |
| DELETE | `/api/v1/customers/:id` | Desativar cliente |
| GET | `/api/v1/customers/:id/statement` | Extrato do cliente |

### Produtos
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/products` | Listar produtos |
| GET | `/api/v1/products/:id` | Buscar produto |
| POST | `/api/v1/products` | Criar produto |
| PUT | `/api/v1/products/:id` | Atualizar produto |
| DELETE | `/api/v1/products/:id` | Desativar produto |
| GET | `/api/v1/products/alerts/low-stock` | Alertas de estoque baixo |

### Estoque
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/stock/movements` | Movimentações |
| POST | `/api/v1/stock/entry` | Entrada de estoque |
| POST | `/api/v1/stock/exit` | Saída de estoque |
| POST | `/api/v1/stock/adjustment` | Ajuste de inventário |
| GET | `/api/v1/stock/report` | Relatório de estoque |

### Receitas / Fichas Técnicas
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/recipes` | Listar receitas |
| GET | `/api/v1/recipes/:id` | Buscar receita com custo |
| POST | `/api/v1/recipes` | Criar receita |
| PUT | `/api/v1/recipes/:id` | Atualizar receita |
| DELETE | `/api/v1/recipes/:id` | Desativar receita |
| POST | `/api/v1/recipes/:id/cost-simulation` | Simular custo por quantidade |

### Produção
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/productions` | Listar produções |
| GET | `/api/v1/productions/:id` | Buscar produção |
| POST | `/api/v1/productions` | Criar ordem de produção |
| PATCH | `/api/v1/productions/:id/start` | Iniciar produção |
| PATCH | `/api/v1/productions/:id/finish` | Finalizar produção |
| PATCH | `/api/v1/productions/:id/cancel` | Cancelar produção |

### Compras
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/purchases` | Listar pedidos de compra |
| GET | `/api/v1/purchases/:id` | Buscar pedido |
| POST | `/api/v1/purchases` | Criar pedido de compra |
| PATCH | `/api/v1/purchases/:id/approve` | Aprovar pedido |
| PATCH | `/api/v1/purchases/:id/receive` | Registrar recebimento |
| PATCH | `/api/v1/purchases/:id/cancel` | Cancelar pedido |

### Vendas
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/sales` | Listar pedidos de venda |
| GET | `/api/v1/sales/:id` | Buscar pedido |
| POST | `/api/v1/sales` | Criar pedido de venda |
| PATCH | `/api/v1/sales/:id/confirm` | Confirmar pedido |
| PATCH | `/api/v1/sales/:id/in-production` | Marcar em produção |
| PATCH | `/api/v1/sales/:id/ready` | Marcar como pronto |
| PATCH | `/api/v1/sales/:id/deliver` | Registrar entrega |
| PATCH | `/api/v1/sales/:id/cancel` | Cancelar pedido |

### Financeiro
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/financial/payables` | Contas a pagar |
| POST | `/api/v1/financial/payables` | Lançar conta a pagar |
| PATCH | `/api/v1/financial/payables/:id/pay` | Registrar pagamento |
| GET | `/api/v1/financial/receivables` | Contas a receber |
| POST | `/api/v1/financial/receivables` | Lançar conta a receber |
| PATCH | `/api/v1/financial/receivables/:id/receive` | Registrar recebimento |
| GET | `/api/v1/financial/cashflow` | Fluxo de caixa |

### Dashboard
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/v1/dashboard` | KPIs gerais |
| GET | `/api/v1/dashboard/top-products` | Produtos mais vendidos |
| GET | `/api/v1/dashboard/top-customers` | Top clientes |
| GET | `/api/v1/dashboard/monthly-chart` | Gráfico mensal vendas x compras |

---

## Credenciais padrão (após seed)

```
Email: admin@kinksist.com
Senha: admin@123
```
> ⚠️ Altere imediatamente após o primeiro login em produção!

---

## Estrutura do Projeto

```
kinksist-api/
├── prisma/
│   ├── schema.prisma      # Modelos do banco
│   └── seed.ts            # Dados iniciais
├── src/
│   ├── routes/            # Rotas da API (por módulo)
│   ├── middleware/        # Auth, validações
│   ├── services/          # Lógica de negócio
│   ├── utils/             # Prisma client, helpers
│   ├── types/             # Types TypeScript
│   ├── app.ts             # Configuração Fastify
│   └── server.ts          # Entry point
├── .env.example
├── render.yaml            # Deploy Render
├── tsconfig.json
└── package.json
```
