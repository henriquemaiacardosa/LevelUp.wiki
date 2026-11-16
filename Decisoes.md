# Decisões de engenharia

| Decisão | Motivo |
|---|---|
| **Prisma 6.19.3 fixo** | v7/v8 eram instáveis e instalaram pastas indesejadas no repo; nunca usar `npm audit fix --force` |
| **bcrypt** (Argon2id descartado) | Maduro, suficiente para o escopo |
| **CommonJS** (sem ESM/TS) | `jest.mock` instável com ESM; migrar não agrega ao MVP |
| **Código em português** | Rastreabilidade RF/RN ↔ código |
| **Arquitetura em camadas e módulos por domínio** | Testabilidade e baixo acoplamento |
| **`server.js` fora de `src/`** | Separa processo de aplicação; Supertest sem porta real |
| **Node 22 em tudo** | Paridade entre CI, Docker e máquinas de desenvolvimento |
| **CI com MySQL real** | Testes de integração fiéis |
| **Deploy por GitHub Actions + SSM** | Sem SSH/FTP; auditável; sem chave de servidor exposta |
| **Usuário IAM em vez de OIDC** | OIDC indisponível na conta; política de menor privilégio |
| **Recusa = `CANCELADA`** | O RFC cita "Recusada", mas o enum não a tem; evita novo status |
| **FA03 → `CANCELADA`** | Segue o texto do RFC; disputa fica fora do MVP |
| **Matchmaking só por disciplina + RN04** | Disponibilidade avançada evolui com RF07 |

## Fora do MVP / trabalho futuro

RF03 (recuperação de senha), RF15 (avaliação da mentoria), RF21 (relatório em PDF) e RF16–18 (módulos avançados de avaliação).
