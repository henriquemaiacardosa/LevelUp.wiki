# Instalação e execução local

## Pré-requisitos

- **Node 22** (mesma versão do CI e do Docker — paridade entre ambientes)
- MySQL 8 em execução local
- Windows: Visual C++ Redistributable (exigido pelo binário nativo `unrs-resolver` do Jest)

## Backend

```bash
cd backend
npm ci
cp .env.example .env      # preencha os valores (nunca versione o .env)
npx prisma migrate deploy
node prisma/seed.js       # disciplinas iniciais
npm start
```

Variáveis do `.env` (veja `.env.example`):

| Variável | Uso |
|---|---|
| `DATABASE_URL` | String de conexão MySQL |
| `JWT_SECRET` | Segredo de assinatura dos tokens |
| `PORT` | Porta da API |
| `CORS_ORIGIN` | Origens permitidas, separadas por vírgula, sem espaços |

## Frontend

```bash
cd frontend
npm ci
npm run dev
```

A URL da API é configurada por variável de ambiente do Vite; veja `frontend/.env.example`.

## Testes

```bash
cd backend && npm test
cd frontend && npm test
```

`prisma.test.js` é um teste com banco real e exige MySQL acessível via `DATABASE_URL`.
