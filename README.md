# acordar-sgc

Agendamento que acorda o SGC (Sistema de Gestão de Contratos) da Embratur, publicado em https://sgc-embratur.replit.app, para ele enviar os lembretes de e-mail do dia.

O sistema fica no Replit Autoscale, que dorme quando ninguém acessa. Dormindo, ele não envia e-mail. O workflow [acordar.yml](.github/workflows/acordar.yml) acessa `/api/healthz` às 8h03, 8h37, 12h07 e 17h07 (Brasília).

Por que um repositório separado e público: repositório público não gasta a cota de minutos de Actions da organização. O código do sistema continua no repositório privado `gtd-embratur/sgc-contratos`. Aqui só existe o agendamento, que acessa um endereço público e não usa senha nem secret.

- Rodar na hora: aba **Actions** → "Acordar o SGC" → **Run workflow**.
- Se o horário de envio mudar nas configurações do SGC, ajustar o primeiro `cron`. Se o endereço mudar, ajustar a `URL`.
- Todo dia 1 o job `manter-ativo` religa o workflow, porque o GitHub desliga agendamentos de repositório público depois de 60 dias sem atividade.
