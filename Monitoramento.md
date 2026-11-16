# Monitoramento e observabilidade

| Item | Implementação |
|---|---|
| Health check | `GET /api/health` consulta o banco (`SELECT 1`); responde 200 ou 503 e registra o erro no log |
| Logs | Driver `awslogs` do Docker envia stdout/stderr da API ao CloudWatch (grupo `levelup-api`, stream `api`); erros 500 são logados com `console.error` |
| Alarmes | `levelup-ec2-status-check` e `levelup-ec2-cpu-alta` |
| Notificação | Tópico SNS `levelup-alertas` envia e-mail |
| Dashboard | CloudWatch `levelup-api`: CPU, rede, estado dos alarmes e logs |

Consulta de logs: CloudWatch → Logs Insights → grupo `levelup-api`.

Teste rápido de disponibilidade:

```powershell
Invoke-RestMethod https://api.18-218-30-234.sslip.io/api/health
```
