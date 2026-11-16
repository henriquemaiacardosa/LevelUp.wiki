# API

Referência completa dos 22 endpoints documentados (request, response, códigos de erro): **[`docs/api.md`](https://github.com/henriquemaiacardosa/LevelUp/blob/main/docs/api.md)** no repositório.

Base URL de produção: `https://api.18-218-30-234.sslip.io/api`

## Convenções

- JSON em requisições e respostas.
- Rotas protegidas exigem `Authorization: Bearer <token>` (JWT, 7 dias, payload `{ id_usuario }`). Sem token ou token inválido → `401`.
- Erros previstos usam o status HTTP adequado (400, 401, 403, 404, 409); erros inesperados → `500` com mensagem genérica e registro no log.
- `senha_hash` nunca é devolvido.

## Módulos

| Prefixo | Conteúdo |
|---|---|
| `/api/auth` | `POST /cadastro`, `POST /login` |
| `/api/users` | `PUT /perfil`, `DELETE /perfil` (anonimização LGPD) e consulta de XP |
| `/api/skills` | `POST /demanda`, `POST /oferta` |
| `/api/matchmaking` | `GET ?id_disciplina=X` — tutores que ofertam a disciplina (exclui o próprio usuário, RN04) |
| `/api/mentorias` | solicitar, confirmar, cancelar, link da reunião, concluir, listar |
| `/api/leaderboard` | ranking por XP |
| `/api/disciplinas` | listagem de disciplinas |
| `/api/disponibilidade` | horários do tutor |
| `/api/tutores` | detalhes do perfil do tutor |
| `/api/health` | **público**: `200 {status:"ok",banco:"ok"}` ou `503 {status:"erro",banco:"indisponivel"}` |

Para métodos, corpos e respostas exatas, consulte `docs/api.md`.
