# Testes e qualidade

## Estratégia (TDD: Red → Green, commits pequenos)

| Camada | Como é testada |
|---|---|
| Service | `repository` mockado com `jest.mock` |
| Controller | `req`/`res` falsos |
| Rotas | Supertest sobre `app.js`, com o middleware JWT real |
| Frontend | Vitest + Testing Library |

Aprendizado: teste com mock não pega bug de camada não mockada (caso do `senha_hash` sem `select`), por isso existem testes de rota com middleware real.

Metas do RFC: cobertura ≥ 75% no backend e ≥ 25% no frontend.

## Integração contínua (`.github/workflows/ci.yml`)

Executa em push e PR para `dev` e `main`:

1. **test** — backend com MySQL 8.0 como service container (credenciais só de teste).
2. **frontend** — testes e build.
3. **sonar** — análise estática no SonarCloud.

Regras do projeto: uma branch por funcionalidade, PR sempre para `dev`, merge somente com CI e Quality Gate verdes.

## Análise estática

SonarCloud com Quality Gate obrigatório no PR (ex.: ações do GitHub Actions fixadas por SHA completo).
