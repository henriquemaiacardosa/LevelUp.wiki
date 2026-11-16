# LevelUp

Plataforma web **P2P de mentoria acadêmica** entre estudantes, com **gamificação por XP**. Conecta alunos com dificuldade em uma disciplina (*Demanda*) a alunos com domínio nela (*Oferta*). Modelo 100% voluntário, sem transações financeiras.

Projeto de TCC — PAC VII, Engenharia de Software, Católica SC.

**Produção:** https://main.dyojwpi7ln2nz.amplifyapp.com
**API:** https://api.18-218-30-234.sslip.io/api (health: `/api/health`)
**Repositório:** https://github.com/henriquemaiacardosa/LevelUp

## Índice

- [Arquitetura](Arquitetura)
- [API](API)
- [Instalação e execução local](Instalacao)
- [Testes e qualidade](Testes-e-Qualidade)
- [Deploy e CI/CD](Deploy)
- [Monitoramento](Monitoramento)
- [Segurança e LGPD](Seguranca-e-LGPD)
- [Decisões de engenharia](Decisoes)

## Fluxo principal

1. O aluno busca tutores por disciplina (matchmaking).
2. Solicita uma mentoria → status **PENDENTE**.
3. O tutor confirma (**CONFIRMADA**) ou recusa (**CANCELADA**).
4. Após a data/hora marcada, o tutor conclui → **CONCLUIDA**.
5. XP: tutor **+50** (`xp_ensino`), aluno **+20** (`xp_aprendizado`). Nível = `floor(xp_total / 100) + 1`.

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | Node 22, Express 5, Prisma 6.19.3, MySQL |
| Frontend | React 19, Vite 8, React Router 7, CSS puro |
| Testes | Jest + Supertest (back), Vitest + Testing Library (front) |
| CI/CD | GitHub Actions, SonarCloud |
| Infra | AWS: Amplify, EC2 (Docker + Caddy), RDS MySQL, CloudWatch, SNS |
