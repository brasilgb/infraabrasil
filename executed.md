# Execução — VETORML-18 com adendo

O VetorLeads registra sugestões comerciais por e-mail na Central para o vendedor enviar com um clique, editar ou descartar. As respostas SMTP exigem um operador. A sincronização IMAP, o envio manual, as campanhas e os follow-ups seguem seus fluxos. O envio autônomo de respostas a e-mails recebidos está fora do escopo atual.

As jornadas simuladas cobrem a resposta humana por e-mail e a automática pelo WhatsApp, do contato comercial à venda e ao feedback no VetorML. Os indicadores registram participação por canal e tipo de atendimento. A Central vincula o contexto entre canais quando há uma identidade inequívoca no CRM do tenant. Receita recebida e campanha de WhatsApp exigem evidências que os fluxos atuais não registram.

A suíte do VetorLeads teve 1.860 testes aprovados e um optativo ignorado. Na revisão isolada, 61 testes passaram. O build Vite e a checagem TypeScript passaram. O VetorML teve 192 testes aprovados na rodada anterior, sem mudanças de código trazidas pelo adendo.

Revisão local do VetorLeads `854fee0`, sobre a implementação multicanal e de atribuição `7316faa`. Contrato de feedback do VetorML no commit `3203222`.

Push concluído em `main` nos repositórios do VetorLeads e do VetorML. Produção usa `vetorleads:main-854fee0` e `vetorml-api:0.18.0-339d14c`. Os cinco serviços atualizados ficaram saudáveis e as migrations foram confirmadas. A automação comercial continuou desativada e o Shadow Mode conservou a configuração anterior.

O backup de rollback está em `backups/vetorml18-20261201T220856Z`. Uma restauração descartável do MySQL validou a migration antes da troca. A prévia em produção confirmou a mensagem #19 no prospect #182 do tenant 1. O vínculo foi aplicado e o assunto decodificado foi verificado na Central. Nenhum lead foi criado e nenhum envio real foi disparado pela execução.

[Relatório VETORML-18](gateway/vetorml/docs/VETORML-18.md)
