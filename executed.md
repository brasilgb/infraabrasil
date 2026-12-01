# Execução — VETORML-10

**01/12/2026 · Implementação concluída; homologação simulada aprovada; homologação real bloqueada por recursos externos.** O `correio.md` mudou da VETORML-09.2 para a VETORML-10. Este registro substitui integralmente o anterior.

- **Estado inicial.** Em produção estavam o VetorML `0.9.2-216a38f` e o VetorLeads `main-c1ca23c`, todos `healthy`. Os dois repositórios já estavam iguais a `origin/main`, e a revisão dos commits publicados não encontrou credenciais nem dados reais. O Shadow está ligado, mas sem nenhum token de tenant, então nada é enviado ao VetorML.
- **Credencial anterior revogada.** `vetorml092-homolog-search` foi desativada (o token recebe 401) e o arquivo do segredo foi apagado.
- **GD resolvido no ambiente de testes.** A imagem `docker/testing/Dockerfile` (`composer:2` + GD) fica fora do contexto de build de produção. Com ela, o `BlogTest` passa.
- **Benchmark da busca.** Foram 196 perguntas versionadas, com os 23 casos da 09.2, separadas por hash em calibração (120) e avaliação final (76). Na partição final, pela API de produção:
  - Regra atual: 85,7% de respostas pertinentes, **35,7% de abstenção correta** e 19 falsos positivos.
  - Perfil calibrado (ajustado só na partição de calibração): 76,2% de pertinentes, 78,6% de abstenção e 7 falsos positivos.
  - **Nenhuma regra atinge 90%/95%.** O e5-small dá a mesma similaridade a perguntas do manual e a funcionalidades inexistentes, e a cobertura lexical pune erros de digitação.
  - Latência no servidor: p50 13,8 ms e p95 19,8 ms. Nenhum vazamento entre tenants (403 para os outros).
- **Motor.** O perfil calibrado ficou **opcional** por `.env`. Os padrões mantêm a regra atual, o que foi comprovado: o código candidato reproduz a API. Ele não virou padrão porque piora o corpus dos testes (13 erros em `test_eval`) e porque a calibração é própria de cada base.
- **Tenant de homologação.** O comando `php artisan vetorml:homolog-tenant` é idempotente e cria um tenant `sandbox`:
  - Sem plano nem cobrança.
  - Fora dos indicadores comerciais globais.
  - Sem campanhas, sem follow-ups e com as respostas automáticas canceladas.
  - Com `--disable` e `--purge` controlados, que nunca atingem o tenant 1.

  Ele não cria usuários nem contas externas. O tenant não foi criado em produção.
- **Homologação simulada aprovada.** O fluxo de 11 passos foi testado com o VetorML simulado, incluindo duplicidade, indisponibilidade, 503 com `Retry-After`, retentativa, concorrência, eventos fora de ordem e um ensaio de ponta a ponta no tenant sandbox sem nenhuma chamada externa. Indicadores e dataset são cobertos pelos testes do VetorML.
- **Observabilidade.** Os mecanismos existentes foram validados em produção, e foi criado o `vetorml:shadow-status`, que mostra contagens, falhas, sinais, latência e fila, sem conteúdo. Consumo atual: `vetorml-api` 527 MiB e `vetorml-worker` 488 MiB (limite de 1 GiB cada), banco com 66 MB, fila vazia e nenhuma falha.
- **Piloto, preparado e não ativado.** Os novos limites são `VETORML_SHADOW_SAMPLE_PERCENT` e `VETORML_SHADOW_MAX_PER_HOUR`, com padrão inalterado. A proposta é começar com 25% e 60 por hora durante 7 dias. Para suspender na hora, basta apagar `volumes/vetorml-shadow/1.token`. Os critérios de interrupção estão no relatório.
- **Testes.** O VetorML passou nos 174 testes. O VetorLeads passou nos 1.808 testes da suíte completa, sem falhas, e o Pint e o PHPStan não apontaram erros.
- **Commits.** No VetorML: `e5f7d88`, `1bdaec9` e `344a6df`. No VetorLeads: `0821e18`. A imagem candidata é `vetorml-api:0.10.0-e5f7d88`, com padrões iguais aos da produção. A do VetorLeads é `vetorleads:main-0821e18`.
- **Bloqueado.** A homologação real precisa de uma caixa de e-mail de teste, de uma sessão WAHA isolada, de um número remetente de teste e da autorização para criar o tenant sandbox.
- **Push e deploy, 01/12/2026, autorizados pelo usuário.** Push sem force: VetorML `d889f7f..344a6df` e VetorLeads `c1ca23c..0821e18`. VetorML `0.10.0-e5f7d88`: sem migração (revisão 0006), backup prévio em `backups/daily/20261201/vetorml.pgdump`, perfil de busca padrão (igual ao anterior). VetorLeads `main-0821e18` nos 3 serviços: dump prévio em `backups/vetorleads_pre_migrate_vetorml10_20261201-131256.sql.gz` e migração `add_sandbox_to_tenants` aplicada, sem nenhuma pendente. Pós-deploy: todos `healthy`, `/ready` ok, site e assets 200, `vetorml:shadow-status` e `vetorml:homolog-tenant` disponíveis, tenant 1 com `sandbox=0` e nenhum erro nos logs. Para reverter, usar `gateway/vetorml/.env.bak-0.9.2-pre-0.10.0` e `docker-compose.override.yml.bak-20261201-vetorml10` (imagens `0.9.2-216a38f` e `main-c1ca23c`). No VetorLeads, rodar `migrate:rollback --step=1` com `-e APP_ENV=local` só nesse comando.
- **Piloto ativado no tenant 1, 01/12/2026 às 13:21, com autorização do usuário.**
  - **Credencial:** `vetorleads-piloto-1` (id 11) só para o tenant 1, com `decisions:evaluate`, `classification:classify` e `decisions:feedback`. O escopo responde 200 no tenant 1 e 403 no tenant 2. O segredo está em `gateway/vetorml/secrets/vetorleads-piloto-1.token` (0600) e foi instalado de forma atômica em `volumes/vetorml-shadow/1.token` (0440, root:33).
  - **Limites no override:** feedback ligado, amostragem de 25% e teto de 60 mensagens por hora. O backup do override anterior está em `docker-compose.override.yml.bak-20261201-pre-piloto`.
  - **Estado inicial:** 0 avaliações e fila vazia. Só o e-mail alimenta o piloto, porque o WhatsApp do tenant 1 está `failed` e o IMAP está `ok`.
  - **Acompanhamento diário:** `docker compose exec vetorleads php artisan vetorml:shadow-status --tenant=1` e, em `gateway/vetorml`, `classification-metrics --application vetorleads --tenant 1`.
  - **Suspensão imediata:** `rm volumes/vetorml-shadow/1.token` e depois `disable-client vetorleads-piloto-1`.
  - **Critérios de interrupção:** os da seção 6 do relatório. Depois de 7 dias dentro dos limites, avaliar a amostragem de 100%.
- **Não feito.** O tenant sandbox não foi criado, a homologação real continua bloqueada e não houve treinamento nem uso de IA paga.

[Relatório VETORML-10](gateway/vetorml/docs/VETORML-10.md)
