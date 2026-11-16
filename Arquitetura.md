# Arquitetura

## Visão geral de produção

```
Navegador ──► AWS Amplify (React/Vite)
                  │  HTTPS
                  ▼
        Caddy (SSL automático) ──► API Express (Docker) ──► RDS MySQL 8.4
                 └────────── EC2 (us-east-2) ───────────┘
```

- **Frontend:** AWS Amplify, branch `main`.
- **Backend:** Express em contêiner Docker na EC2; o Caddy faz proxy reverso e emite o certificado HTTPS automaticamente (`deploy/docker-compose.yml`: serviços `api` e `caddy`).
- **Banco:** RDS MySQL (fora do disco local). Trocar de ambiente é só mudar `DATABASE_URL`.

## Camadas do backend

```
Rota → Controller → Service → Repository → Prisma → MySQL
```

| Camada | Responsabilidade |
|---|---|
| Route | Mapeia URL/verbo e aplica middlewares (ex.: JWT) |
| Controller | Lê `req`, chama o service, devolve `res` com o status HTTP |
| Service | Regras de negócio (máquina de estados, XP, validações) |
| Repository | Único ponto de acesso ao Prisma |

Organização por domínio em `backend/src/modules/`: `auth`, `users`, `skills`, `matchmaking`, `mentorias`, `leaderboard`, `disciplinas`, `disponibilidade`, `tutores`, `health`.

`server.js` fica fora de `src/` de propósito: separa "ligar o processo" da "aplicação" (`app.js`), o que permite testar com Supertest sem abrir porta.

## Modelo de dados

Tabelas: `Usuario`, `Disciplina`, `Inventario_Habilidades`, `Mentoria` (e a de disponibilidade do tutor).
Enums: `TipoHabilidade` (OFERTA/DEMANDA); `StatusMentoria` (PENDENTE/CONFIRMADA/CONCLUIDA/CANCELADA).
`Usuario` guarda `xp_ensino` e `xp_aprendizado`. Migrações versionadas em `backend/prisma/migrations`.

## Máquina de estados da mentoria

```
PENDENTE ──► CONFIRMADA ──► CONCLUIDA
    │             │
    └──► CANCELADA ◄┘
```

- A recusa do tutor é mapeada para `CANCELADA`.
- Não é possível concluir antes de `data_hora` (o botão "Concluir" fica desabilitado no front e a API recusa).
- Não é possível confirmar uma mentoria pendente cujo horário já passou (409).
- Concluir atribui XP em transação.

## Frontend

React 19 + Vite 8, React Router 7, CSS puro. Telas: autenticação, dashboard, habilidades, busca de tutores, mentorias, leaderboard.
