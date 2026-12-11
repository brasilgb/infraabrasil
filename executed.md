# Execução — A1 Monitor: visão Produtos com os cinco produtos

Data: 11/12/2026. O `correio.md` mudou desde a última execução. A ordem anterior era a publicação do A1 Monitor; a nova limita a visão Produtos a cinco produtos e adiciona health check. Por isso foi executada. O relatório anterior está em `/var/tmp/vetor-scratch/executed-antes-produtos-2026-12-11.md`.

**Resultado: publicado.** A visão Produtos está em produção em https://monitor.abrasilsistemas.com.br/monitor/products e mostra exatamente VetorOS, VetorSales, VetorSmart, VetorFlex e VetorLeads, todos **Disponível**. O commit já está no GitHub. A pendência principal do operador é abrir o painel logado e conferir a tela, porque não consegui fazer esse login (seções 4 e 6).

## 1. SHAs publicados

| Item | Antes | Publicado |
|---|---|---|
| A1 Monitor (`gateway/monitor`, main) | `6e02407` | **`d6970d0`**, imagem `a1-monitor:main-d6970d0` |
| VetorOS | `vetoros:main-3829be5a` | sem alteração |
| VetorLeads | `vetorleads:main-5350b45` | sem alteração |
| VetorSales, VetorSmart, VetorFlex | — | sem alteração; só o `/up` passou a ser lido pela rede interna |
| infra-abrasil | `a646553`, com alterações locais | sem commit (o checkout continua divergente do remoto; ver seção 6) |

O commit do A1 foi criado na VPS. No primeiro momento o push falhou por falta de credencial. Depois disso:
- foi gerada a deploy key `/root/.ssh/vetormonitor_deploy`, com o alias `github-vetormonitor` no `/root/.ssh/config`, e o operador a cadastrou no GitHub com permissão de escrita;
- o remoto passou a ser `git@github-vetormonitor:brasilgb/vetormonitor.git`;
- **o push foi feito (`6e02407..d6970d0`)**. Pelo `git ls-remote`, `origin/main` está em `d6970d0`, sincronizado com a VPS.

## 2. Alterações no A1 (`d6970d0`)

- **`config/monitor.php`**:
  - nova lista `products`, que define os cinco produtos e a ordem de exibição;
  - novo bloco `health_checks`, que define as URLs do VetorSales, do VetorSmart e do VetorFlex (`A1_VETORSALES_URL`, `A1_VETORSMART_URL` e `A1_VETORFLEX_URL`).
- **`MonitorMetricsService`**:
  - `liveProducts()` monta a visão;
  - VetorOS e VetorLeads continuam lidos pela API de conexões WhatsApp, agora com o tempo de resposta;
  - os três novos usam `healthSnapshot()`, que lê o `GET /up` do Laravel, o health check da própria aplicação.
  - **Estados**:
    - **Sem integração** quando a URL ou o token não estão configurados;
    - **Indisponível** quando a origem configurada falha (erro HTTP, timeout ou DNS);
    - **Disponível** nos demais casos.
  - **Coleta independente**: cada produto tem o próprio `try/catch` e o próprio cache (`monitor:health:<slug>` ou `monitor:connections:<slug>`). Em caso de falha, a tela exibe a última amostra preservada, com tempo de resposta e horário.
  - Os timeouts são de 3 s para conexão e 5 s no total.
- **`MonitorController::products`**: em modo live, renderiza a nova página `monitor/products`. No simulador local, o comportamento antigo continua igual.
- **Frontend**:
  - **`monitor/products.tsx`**: um cartão por produto, com estado, tempo de resposta, horário da última coleta e, para VetorOS e VetorLeads, tenants, conexões ativas, quantos estão no limite e bloqueios.
  - **Menu do modo live**: agora mostra "Visão geral" e "Produtos".
  - **Dashboard**: indica "sem integração" na linha de origens.
- **Testes**: dois testes novos em `MonitorDashboardTest`.
  - O primeiro confirma que a lista tem exatamente os cinco produtos, na ordem configurada, e que cada estado aparece corretamente. Também confirma que a falha de um produto preserva a última amostra dele enquanto os demais continuam atualizando.
  - O segundo confirma que a página live renderiza o componente `monitor/products` com os cinco produtos.

## 3. Infra (local, sem commit)

- **`nginx/conf.d/apps.conf`**: novos server blocks `vetorsales-internal`, `vetorsmart-internal` e `vetorflex-internal`.
  - Servem **só** `location = /up`. Qualquer outro caminho retorna 404.
  - O acesso segue a mesma regra dos blocos internos existentes: `allow 172.18.0.0/16`, com `deny` para o host 172.18.0.1 e para todo o resto.
  - **VetorSmart**: o `trustHosts` da aplicação rejeitava o host interno com 400. O bloco agora envia `HTTP_HOST vetorsmart.com.br`.
  - **VetorFlex**: o bloco faz proxy para `vetorflex-web:80`, com `Host: vetorflex.com.br`.
- **`docker-compose.yml`**:
  - imagem do A1 passou para `a1-monitor:main-d6970d0`;
  - entraram as variáveis `A1_VETORSALES_URL`, `A1_VETORSMART_URL` e `A1_VETORFLEX_URL`, com padrão `http://<produto>-internal`. Se uma delas for definida vazia no `.env`, o produto aparece como "Sem integração";
  - os três aliases foram adicionados ao nginx.
- **`.env.example`**: documenta as três variáveis opcionais.
- **Publicação**:
  1. `nginx -t` e reload;
  2. teste das rotas internas;
  3. `docker compose build a1-monitor`;
  4. `up -d --no-deps nginx a1-monitor`. O nginx foi recriado para receber os aliases, e os sites ficaram fora do ar por alguns segundos.
- Cópias anteriores: `/var/tmp/vetor-scratch/a1-deploy/apps.conf.before-products` e `/var/tmp/vetor-scratch/a1-deploy/compose.before-products.yml`.

## 4. Homologação

| Teste | Resultado |
|---|---|
| Suíte completa do A1, em cópia em `/var/tmp/vetor-scratch/a1-products` | **28 passed**, 7 skipped (125 assertions) |
| `tsc --noEmit` | OK |
| `vp check` em `products.tsx` | OK |
| Pint | OK |
| `/up` pela rede do A1: `vetorsales-internal`, `vetorsmart-internal`, `vetorflex-internal` | 200 nos três. Qualquer outro caminho dá 404. |
| Host interno chamado a partir do host da VPS | 403 |
| Sites públicos depois de recriar o nginx: VetorOS, VetorLeads, VetorSales, VetorSmart, VetorFlex, ABrasil | 200 nos seis. O monitor responde 302 para o login. |
| `/monitor` e `/monitor/products` sem login | 302 para `/login` |
| `liveProducts()` no container de produção | Exatamente 5 produtos, todos **available**: VetorOS (48 ms), VetorSales (28 ms), VetorSmart (22 ms), VetorFlex (9 ms), VetorLeads (47 ms). |
| Métricas de WhatsApp em produção | VetorOS: 8 tenants, 2 conexões ativas. VetorLeads: 2 tenants, 1 conexão ativa. |
| Falha simulada: container avulso com `A1_VETORSMART_URL` inválida, sem tocar no serviço, duas coletas | VetorSmart **unavailable** nas duas, preservando a amostra de 15:05:54 (22 ms). Os outros quatro continuaram **available**, com a última coleta avançando de uma rodada para a outra. |
| Sem integração: container avulso com `A1_VETORFLEX_URL` vazia | VetorFlex **not_configured**; os demais continuaram **available** |
| Saúde | Os 25 containers da infra e os 5 do VetorFlex estão healthy. Não houve 5xx no nginx. |

**Painel autenticado: não foi verificado.** A senha em `/root/a1-monitor-acesso.txt` não confere mais, porque a conta foi atualizada às 14:58, como o relatório anterior recomendava. Não alterei a conta do operador. Tentei criar um usuário interno temporário para a verificação, mas o ambiente negou a ação, e não insisti. Os dados que a página exibe foram conferidos acima, direto no serviço de produção.

Uma observação: uma origem com hostname que não resolve levou cerca de 7 s para falhar na simulação, por causa do DNS. Isso não bloqueia os demais produtos, mas atrasa a resposta da página enquanto durar.

## 5. Rollback

1. No `docker-compose.yml`, volte a imagem do A1 para `a1-monitor:main-6e02407`. A imagem foi mantida. Depois, rode `docker compose up -d --no-deps a1-monitor`.
2. Opcional: restaure `/var/tmp/vetor-scratch/a1-deploy/apps.conf.before-products` e rode `nginx -s reload`. Os blocos novos são inofensivos se ficarem.

Não há migrations envolvidas.

## 6. Pendências

1. ~~Push do A1~~: concluído, `origin/main` está em `d6970d0`.
2. **Conferência visual no painel logado:** entre com a sua conta em https://monitor.abrasilsistemas.com.br/monitor/products e confira os cinco cartões. Depois, apague `/root/a1-monitor-acesso.txt`; a senha dele já não vale.
3. **Checkout da infra divergente** (continua da execução anterior). Nada foi commitado. A reconciliação com `origin/main` (`40bd21e`) precisa incluir também as alterações desta execução:
   - `docker-compose.yml`
   - `nginx/conf.d/apps.conf`
   - `.env.example`
4. **Itens da execução anterior que continuam abertos:**
   - a indicação "Não monitorado" para os bloqueios do VetorOS;
   - o endpoint de conexões também exposto nos vhosts públicos (protegido por token).
