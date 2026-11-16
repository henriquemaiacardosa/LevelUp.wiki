# Deploy e CI/CD

## Fluxo

```
PR → dev → (release) PR → main
                         │
                         ▼
                 CI (testes + Sonar) verde
                         │
                         ▼
        Workflow "Deploy" (workflow_run, só se CI = success)
                         │  AWS SSM Run Command
                         ▼
        EC2: git pull + docker compose up -d --build
```

- **Frontend:** o Amplify faz build e publicação automaticamente a cada push na branch `main`.
- **Backend:** `.github/workflows/deploy.yml` roda após o CI da `main` e executa o deploy na EC2 via **AWS Systems Manager (SSM)**.
- **Sem SSH nem FTP:** a porta 22 fica fechada em produção; não há deploy manual.
- `concurrency` evita dois deploys simultâneos; o workflow espera o resultado do comando e falha se não for `Success`.

## Credenciais

- Usuário IAM dedicado com política mínima (`SendCommand` restrito ao documento `AWS-RunShellScript` e à instância).
- Chaves guardadas em **GitHub Secrets** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`); nunca no repositório.
- OIDC foi avaliado, mas indisponível na conta; a escolha foi o usuário IAM de menor privilégio.
- A EC2 usa uma role IAM (`AmazonSSMManagedInstanceCore` + envio de logs ao CloudWatch).

## Infraestrutura (us-east-2)

| Recurso | Função |
|---|---|
| Amplify | Hospeda o frontend |
| EC2 `levelup-api` | Docker: API + Caddy (HTTPS automático) |
| RDS MySQL 8.4 | Banco de dados |
| CloudWatch + SNS | Logs, alarmes e e-mail de alerta |

Segredos da API ficam em `deploy/.env` no servidor (fora do git): `PORT`, `DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGIN`, `API_DOMAIN`.
