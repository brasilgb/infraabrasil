# Execução — VETORML-09.2

**01/12/2026 · Implementação concluída; ensaio de ponta a ponta bloqueado por recursos externos.** O `correio.md` mudou da VETORML-09.1 para a VETORML-09.2. Este registro substitui integralmente o anterior.

- **Correlação por mensagem, concluída.** A causa raiz era que o job Shadow descartava o `trace_id` e os sinais humanos eram gravados por conversa. Agora cada mensagem gera uma avaliação no VetorLeads, criada antes da classificação e idempotente. Os sinais da Central apontam para essa avaliação e chegam à decisão no VetorML com `event_key` idempotente. Sinais anteriores à decisão ficam pendentes e são reencaminhados quando ela chega. O isolamento por tenant foi testado. No VetorML a mudança vem com a migração 0006.
- **Dataset versionado, concluído.** O comando é `export-dataset`. O texto sai minimizado e deduplicado, com conflitos excluídos e partições por conversa. Os sinais implícitos ficam em arquivo separado. O manifesto traz SHA-256, e a exportação é reprodutível, o que foi testado com dados sintéticos. Não houve treinamento.
- **Indicadores, validados.** Os números do `classification-metrics` foram conferidos por SQL direto. Ele mostra revisões pendentes, decisões inconclusivas, degradação, sinais, erros e precisão revisada, que fica `null` quando não há revisões.
- **API híbrida, executada.** Foi criada a credencial restrita `vetorml092-homolog-search` (`knowledge:search`, tenant `vetorml08-test`), com o token em arquivo 0600. Das 17 perguntas operacionais, 12 tiveram resposta pertinente, 4 parcial e 1 inadequada. Das 6 sem resposta, 4 tiveram abstenção correta. O falso positivo "Como ajusto isso?" foi corrigido: o atalho lexical agora exige ao menos dois termos, sem mexer nos limiares. O caso "folha de pagamento no VetorLeads" segue aberto e precisa de calibração com perguntas fora de escopo.
- **Testes.** O VetorML passou em 169 testes. O VetorLeads passou em 1.799, com uma falha ambiental conhecida (`BlogTest`, falta GD), e o PHPStan não apontou erros.
- **Imagens.** Foram geradas `vetorml-api:0.9.2-216a38f` e `vetorleads:main-c1ca23c`. As migrações foram ensaiadas sobre cópias atuais da produção (upgrade, rollback e upgrade). O healthcheck e o `/ready` passaram.
- **Commits locais.** No VetorML: `216a38f` e `d889f7f`. No VetorLeads: `c1ca23c`.
- **Bloqueado.** Para o ensaio de ponta a ponta faltam um tenant de teste no VetorLeads (só existe o tenant 1), uma caixa de e-mail de teste, uma sessão WAHA isolada e um número remetente de teste.
- **Deploy, 01/12/2026, autorizado pelo usuário, na ordem indicada.** Primeiro o VetorML `0.9.2-216a38f`, com migração 0006 e backup prévio em `backups/daily/20261201/vetorml.pgdump`. Depois o VetorLeads `main-c1ca23c`, com a migração `create_vetorml_shadow_evaluations`. Todos os serviços ficaram `healthy`. No teste real, "Como ajusto isso?" passou a retornar sem evidência. Nenhum tenant tem credencial Shadow, então nada é enviado ao VetorML. Para reverter, usar `.env.bak-0.6.0-pre-0.9.2` e `docker-compose.override.yml.bak-20261201-vetorml092`.
- Sem push, ativação do piloto ou treinamento.

[Relatório VETORML-09.2](gateway/vetorml/docs/VETORML-09.2.md)
