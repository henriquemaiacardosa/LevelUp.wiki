# Segurança e LGPD

## Controles implementados

- Senhas com **bcrypt** (10 rounds); nunca devolvidas pela API.
- **JWT** com expiração de 7 dias; middleware Bearer devolve 401.
- Mensagem genérica "Credenciais inválidas" (evita enumeração de usuários).
- Verificação de propriedade: só as partes da mentoria agem sobre ela.
- Validação de e-mail sem regex vulnerável a ReDoS.
- CORS restrito às origens configuradas.
- Segredos fora do repositório (`.env` ignorado; GitHub Secrets para CI/CD).
- Banco em RDS, HTTPS ponta a ponta, porta SSH fechada, usuário IAM com privilégio mínimo.
- Análise estática (SonarCloud) a cada PR.
- Mapeamento de erros do Prisma (P2002 → 409, P2003 → 404/400) sem vazar detalhes internos.

## LGPD

- **Minimização:** só dados necessários (nome, e-mail, curso, semestre).
- **Direito de exclusão:** `DELETE /api/users/perfil` anonimiza o usuário em **transação** — dados pessoais são removidos e o histórico agregado é preservado sem identificação.
- Sem transações financeiras nem dados sensíveis.
