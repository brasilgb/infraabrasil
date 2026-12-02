# Execução: VETORLEADS, ajustes da homologação e gaveta lateral de ajuda

Data: 02/12/2026. O `correio.md` atual traz a ordem "VETORLEADS — Ajustes da homologação e gaveta lateral de ajuda". Ela é diferente do último relatório registrado aqui (VETORML-18), por isso foi executada. Este arquivo substitui o relatório anterior.

**Resultado: implementado, validado e publicado.** O commit e o deploy foram autorizados depois, em 02/12. Não houve push.

## Antes de começar

- O projeto é `gateway/vetorleads`, na branch `main` (HEAD `854fee0`). O projeto não tem `AGENTS.md`. As instruções locais estão em `INSTRUCOES_ABRASILSISTEMAS.md`.
- A árvore já tinha alterações sem commit de uma rodada anterior, de 01/12. Elas foram preservadas sem mudanças:
  - `CompanyWhatsappConnection`: limpa a falha antiga quando a conexão volta;
  - `InboxIntake`: e-mail automático não conta como resposta do cliente;
  - `ProposalLifecycle`: link revogado não registra visualização nem decisão;
  - os testes correspondentes.
- A validação rodou no host, com PHP 8.4 e Node 20, sem Docker.
  - Os testes usam SQLite em memória.
  - O navegador rodou numa instância descartável com SQLite em `/var/tmp`, já removida.
- **Cuidado encontrado:** o Nginx monta `gateway/vetorleads/public` do host. Um `npm run build` comum sobrescreveria o `public/build` que está em produção. Por isso o build foi gerado fora do projeto, com `--outDir`, e `public/build` continuou intacto.

## 1. Ajuda em gaveta lateral direita

**Como era:** "Ajuda" navegava para `/ajuda/<artigo>`, e a página trocava. O formulário aberto perdia os valores. A busca abria um diálogo modal.

**Como ficou:** "Ajuda", o botão de busca e o Ctrl+K abrem uma gaveta não modal.

- **Comportamento:** a gaveta não tem backdrop, não trava a rolagem global e não prende o foco.
- **Estado:** fica num store de módulo (`resources/js/lib/help-drawer.ts`). Assim, a busca, o artigo aberto e a posição de leitura sobrevivem a fechar e reabrir a gaveta e a trocas de página.
- **Desktop:** a gaveta ocupa 24rem à direita, e o conteúdo recua a mesma medida. Menus, formulários, rodapés e o botão salvar continuam clicáveis. A gaveta tem rolagem própria.
- **Telas estreitas:** a gaveta vira um painel inferior com 60vh de altura, que recolhe numa barra de 56px.
  - Ao recolher, o artigo e a rolagem são preservados.
  - A página ganha um respiro inferior, para que o rodapé do formulário fique alcançável.
- **Navegação:** o artigo é lido via JSON, com o mesmo conteúdo sanitizado da Central (`GET /ajuda/artigo/{slug}`). A busca "em todo o conteúdo" usa `GET /ajuda/indice/busca`.
  - Links internos `/ajuda/...` abrem dentro da gaveta.
  - Ctrl/⌘-clique abre o link em nova aba.
  - Anterior e próximo artigo continuam disponíveis, assim como o atalho para a Central.
- **Contexto da tela:** o cabeçalho com `help` registra o artigo da tela, e a busca mostra esse artigo em "Nesta tela". Também há um mapa de rotas para as telas sem `help`.
- **Acessibilidade:** o botão Fechar tem rótulo. Esc fecha a gaveta e devolve o foco a quem abriu. As áreas de toque têm pelo menos 40px.
- **Preservado:** Ctrl+K, o assistente do manual, os links internos e a edição do manual no RootAdmin, que não foi tocada.

**Aceite no navegador (Playwright + Chromium): 21 de 21 verificações OK, sem erro de JS.**

- **Desktop:** o teste preencheu o formulário de lead, abriu a ajuda pelo Ctrl+K e navegou por um link interno sem trocar de página. Com a gaveta aberta, continuou digitando, trocou um seletor e conferiu que o botão "Criar lead" não ficou coberto.
- **Teclado:** Esc fechou a gaveta e o foco voltou ao botão que a abriu. A "Ajuda" contextual abriu o artigo da tela, e Fechar devolveu o foco.
- **Mobile (390×844):** o painel recolheu e expandiu, e a busca, o artigo e o scroll de 600px foram preservados. O formulário manteve os valores, e o botão salvar ficou alcançável com o painel aberto e recolhido.

## 2. Captação e processamento de prospects

O diagnóstico usou dados reais do tenant 1, só em leitura.

### "Resultados" e a falsa duplicidade com a Emibê

**Causa confirmada:** o registro #205 "Resultados" veio da extensão no modo "selecionado", numa URL de **pesquisa** (`/maps/search/…`, sem Place ID nem FTID).

- O `h1` era o título da lista, e o telefone, o site e a nota vieram do primeiro card (Emibê).
- A "duplicidade" foi sinalizada por domínio e telefone iguais (`matches: [domain, phone]`), e essa evidência existia só por causa desse registro falso.

**Correção na extensão (1.4.1):**

- Rótulos de interface ("Resultados", "Patrocinado" etc.) nunca viram empresa.
- O modo "selecionado" exige o painel de um lugar.
- Toda captura precisa de Place ID, FTID ou URL `/maps/place/`.

**Correção no servidor:** `ExtensionProspectImporter::captureProblem` valida a mesma estrutura. Os itens ignorados voltam na resposta (`ignored`, `ignored_items`) e não viram prospect.

**Duplicidades legítimas** continuam sinalizadas: mesmo telefone e mesmo site sem identificação do lugar, como num cadastro de outra origem. Recapturar o mesmo lugar atualiza o prospect, sem duplicar, e nenhuma captura é descartada automaticamente.

O registro #205 já existente em produção **não foi alterado**. Ele pode ser removido pela tela, com a ação existente, depois do deploy.

### "Produto incompatível" nos 21 não elegíveis

**Causa confirmada:** no ICP do tenant 1, `require_validation` está ativo. As fontes opcionais (busca web, Instagram, Google Places) estão desligadas.

- As capturas do Maps não têm CNPJ, e 20 das 21 não têm site.
- Sem isso, a validação gratuita sempre resulta em "indeterminada".
- O processador rotulava esse bloqueio como "Produto incompatível: Validação empresarial…".

**Correção:** a nova classe `ProspectEligibility` dá códigos estruturados aos bloqueios, com rótulo, motivo e próximo passo. A mesma classificação vale para o lote, para a linha (Processar) e para o envio individual (`ProspectConverter`) e na revisão comercial manual.

| Categoria | Quando |
|---|---|
| Validação empresarial pendente | Sem validação, validação vencida ou atividade não confirmada |
| Revisão comercial pendente | Situação divergente, revisão comercial ou recusa do conversor |
| Dados insuficientes | Sem canal de contato, CNPJ inválido ou verificação incompleta |
| Produto incompatível | Só baixa aderência ao produto e ao ICP |
| Possível duplicidade / Não contatar / Encerrada | Inalterados |

- A lista mostra o rótulo, o motivo e o "Próximo passo", com um botão "Resolver" que abre o detalhe.
- Bloqueios já conhecidos aparecem **antes** do processamento, como "Pendência conhecida".
- "Validação empresarial pendente" deixou de ser "não elegível" e passou a "Necessita atenção".
- Os critérios não mudaram: a mesma validação continua obrigatória.

### "Analisado" e "Aguardando processamento"

Cada linha agora diz em uma frase a etapa concluída e o que falta. Exemplos:

- "Análise concluída. Falta processar para enviar ao CRM."
- "Falta analisar e processar…"
- "Concluído: o lead está no CRM."

### "Processar leads", "Validar empresa" e o caso Smart Workshop - Azenha

O caso Smart Workshop - Azenha foi reproduzido com dados controlados.

- **Processar leads:** já executa a validação empresarial gratuita (BrasilAPI pelo CNPJ e o site oficial) dentro da própria fila de análise. Não precisa agendar outra.
- **Validar empresa:** enfileira o job `ValidateCompany` com as mesmas fontes, porque as opcionais estão desligadas no tenant 1. Por isso a Smart Workshop, sem CNPJ e sem site, continua indeterminada (validações #279 e #282 em produção).
- **Ação direta:** quando falta identificação, o detalhe do prospect agora tem "CNPJ / Site oficial" com o botão "Salvar identificação". O CNPJ é validado pelos dígitos verificadores, via `PATCH` do prospect.
- **Andamento:** depois de "Validar empresa", o histórico se atualiza sozinho a cada 5 s, por até 1 min, e recarrega a lista quando o resultado chega. Antes era preciso clicar em "Atualizar resultado".
- **Fontes pagas:** busca web e Google Places **não** são acionadas pelo fluxo assistido. Elas têm custo e estão desligadas.
- O processamento não envia mensagens, não inicia campanhas e não consome IA. Nos testes, a única requisição HTTP foi à BrasilAPI.

**Aceite (testes):**

- Ao importar "Resultados" junto com a Emibê, só a empresa entra e não há duplicidade.
- Um lote com uma empresa apta, uma pendente e uma duplicata real terminou assim:
  - a apta entrou no CRM;
  - a pendente ficou com "Validação empresarial pendente" e a ação seguinte;
  - a duplicata foi identificada.
- Reprocessar não criou novo lead, não enviou e-mail e não fez outra requisição HTTP.
- A proposta em rascunho a partir do lead continua coberta pelo `ProposalJourneyTest`, que passou.

## 3. Dashboard e navegação RootAdmin

### Cartão 0 × funil 1

**Causa confirmada:** são métricas diferentes. O cartão conta a situação atual (Qualificado + Em negociação). O funil conta a progressão: cada etapa inclui quem avançou além dela, inclusive as vendas. Um lead que virou venda conta 1 no funil e 0 no cartão.

**Correção:** só os rótulos mudaram.

- O cartão passou a se chamar "Qualificados em aberto", com a nota "Situação atual, criados no período (sem vendas)".
- O funil passou a mostrar "Contatados ou além", "Qualificados ou além" e "Em negociação ou além", com uma descrição que explica a progressão.
- O teste usa um lead que já virou venda: 0 no cartão e 1 no funil.

### "Ir ao dashboard"

**Causa confirmada:** o `/dashboard` redireciona o RootAdmin sem empresa para `/root`, a visão geral administrativa, que é o destino correto para esse perfil.

**Correção:** o logo agora aponta direto para `/root` com o rótulo "Ir à visão geral administrativa". Para o usuário de tenant, o logo continua "Ir ao dashboard". As permissões não mudaram, e o redirecionamento já estava coberto pelo `UxRestructureTest`.

## 5. Validações complementares

- **Central de mensagens:** um teste novo usa uma mensagem [HOMOLOG] em **e-mail e WhatsApp**. Ele confirma a entrada pelo canal, a busca e o filtro, e a pasta em que o item reaparece após cada operação:

  | Operação | O item reaparece em |
  |---|---|
  | Arquivar | Arquivadas |
  | Desarquivar | Entrada |
  | Spam | Spam |
  | Não é spam | Entrada |
  | Lixeira | Lixeira |
  | Restaurar | Entrada |

  Não houve falha para corrigir. Uma mensagem nova também traz arquivadas e lixeira de volta à Entrada; o spam continua no spam, já coberto antes.
- **WhatsApp no RootAdmin:** a tela não distinguia o horário da consulta. A frase "Estado da última consulta" aparecia sem horário.
  - Foi criada a coluna `last_checked_at` (migration `2026_12_05_100000`), gravada a cada consulta de estado.
  - A tela mostra "Última consulta" separada de "Última atividade da sessão".
  - Validado com uma sessão conectada (WORKING) e outra desconectada (STOPPED): a consulta é gravada e a atividade não muda.
- **Tenant 1:** "Sem plano (legado)" e "Não informado" são esperados, porque `plan_id` e `subscription_status` são nulos num tenant anterior aos planos.
  - O acesso comercial depende só do papel e de `SAAS_COMMERCIAL_ENABLED`.
  - Plano nulo significa sem limite de usuários e sem cota de prospects.
  - Nada foi alterado.
- **Jornada comercial até a venda:** coberta em simulação pelo `ProposalJourneyTest`: envio, visualização, aceite, registro da venda, histórico e indicadores.
  - **Pendente:** o envio real a um destinatário de teste autorizado. Esta rodada não autoriza envio nem deploy, e o código novo ainda não está em produção.

## Comandos e resultados

| Comando | Resultado |
|---|---|
| `php artisan test` (suíte completa, paralela) | **1.879 aprovados**, 1 optativo ignorado, 0 falhas |
| Testes focados novos e alterados | Todos passaram: `ProspectHomologationAdjustmentsTest` (13), `HelpCenterTest`, `CommercialReportsTest`, `InboxOrganizationTest`, `TenantWhatsappNumberTest` |
| `node --test` da extensão | 19/19 |
| Pint e PHPStan nos arquivos alterados | Sem pendências |
| `tsc --noEmit`, ESLint e Prettier | Sem erros |
| `vite build` (`--outDir` fora do projeto) | OK em 23 s |
| Playwright (desktop, mobile e teclado) | 21/21 |

## Arquivos alterados (`gateway/vetorleads`)

- **Novos:**
  - `app/Services/Prospecting/ProspectEligibility.php`
  - `database/migrations/2026_12_05_100000_add_last_checked_at_to_tenant_whatsapp_connections.php`
  - `resources/js/lib/help-drawer.ts`
  - `resources/js/components/{help-drawer,help-article-body,prospect-identity-form}.tsx`
  - `tests/Feature/ProspectHomologationAdjustmentsTest.php`
- **Backend:**
  - `ProspectLeadProcessor`, `ProspectCommercialContext`, `ProspectConverter`, `ProspectCommercialReview`, `ExtensionProspectImporter`
  - `AnalyzeProspectBatch`
  - `ProspectingController` (estado da lista e `PATCH` de CNPJ e site), `Api/ProspectImportController`, `HelpCenterController`, `Root/AdministrationController`
  - `CommercialReports`, `CompanyWhatsappConnection`, `TenantWhatsappConnection`
  - `routes/web.php`
- **Frontend:**
  - Ajuda: `help-link`, `help-search`, `help/center`
  - Layouts: `app-sidebar-layout`, `app-header-layout`
  - Prospects: `prospect-processing`, `prospecting-results`, `company-validation`
  - Painéis: `dashboard`, `commercial/report`, `app-sidebar`, `root/whatsapp`
- **Extensão:** `services/maps.js` e o teste, com a versão 1.4.1 em `manifest.json` e `package.json`.
- **Testes ampliados:** `CommercialReportsTest`, `HelpCenterTest`, `InboxOrganizationTest`, `TenantWhatsappNumberTest`.

## Commit e deploy (02/12/2026, ~12:33 UTC, autorizado)

- **Commit:** VetorLeads `849ca06` na `main`, local, sem push. Inclui as correções de 01/12 que estavam pendentes.
- **Backup do banco:** `backups/vetorleads_pre_homolog_ajuda_20261202-123246.sql.gz`.
- **Rollback:** override em `docker-compose.override.yml.bak-20261202-homolog-ajuda`, com a imagem `vetorleads:main-854fee0`.
- **Imagem:** `vetorleads:main-849ca06`, usada pelo app, pelo worker e pelo scheduler. A subida foi com `up -d --no-deps` e depois `nginx -s reload`.
- **Migration:** `2026_12_05_100000` aplicada. `migrate:status` não mostra nenhuma pendente.
- **Saúde:** os três serviços estão healthy.
  - `https://vetorleads.com.br/login` e `/up` respondem 200, e os assets novos também respondem 200.
  - `/ajuda/artigo/*` exige login.
  - Nenhum erro nos logs.
- **Conferência em produção (só leitura):**
  - a Smart Workshop (#203) é classificada como "Validação empresarial pendente", com a ação "Informe o CNPJ ou o site oficial…";
  - "Resultados" é recusado pelo importador.

## Pendências reais

1. **Push:** o repositório do VetorLeads e a infra não foram enviados ao remoto. Não rodar `npm run build` direto em `gateway/vetorleads`, por causa do mount do `public` no Nginx.
2. **Extensão 1.4.1:** precisa ser assinada e publicada (`npm run sign`). Até lá, o servidor já ignora o cabeçalho "Resultados" enviado pela versão 1.4.0.
3. **Dados existentes no tenant 1:**
   - Os prospects já processados mantêm o motivo antigo até um novo "Processar leads".
   - O #205 "Resultados" deve ser excluído pela tela.
   - A Smart Workshop e os demais sem CNPJ ou site precisam da identificação, ou de outra decisão sobre o ICP, para sair de "Validação empresarial pendente".
4. **Jornada comercial real:** falta o envio a um destinatário de teste autorizado.
