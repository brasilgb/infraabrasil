# OMNICHANNEL-13 — Consolidação e preparação da implantação do VetorFlex

## 1. Diretrizes

A OMNICHANNEL-12.1 está aprovada.

O VetorFlex entra oficialmente na fase de preparação para produção. Não iniciar novos módulos, não ampliar o escopo funcional e não reestruturar a arquitetura existente sem necessidade comprovada.

O objetivo é disponibilizar uma plataforma estável, segura, comercialmente configurável e preparada para receber os primeiros clientes.

Diretório: `gateway/vetorflex/`.

## 2. Consolidação do Git

Autorizada a consolidação da OMNICHANNEL-12.1.

- Conferir o diff completo antes do commit.
- Verificar a ausência de credenciais, dumps, backups, arquivos temporários e dados de demonstração indevidos.
- Preservar correio.md e executed.md fora do commit.
- Consolidar as alterações.
- Realizar push do ramo omnichannel-12.
- Criar pull request para main.
- Não utilizar force push.
- Verificar conflitos e apresentar o estado final.

Manter as colunas de 2FA existentes. Não realizar migrations exclusivamente para limpeza dessas colunas.

## 3. Preparação da infraestrutura

Analisar a infraestrutura existente da ABrasilSistemas e preparar a implantação do VetorFlex seguindo o padrão das demais aplicações.

Verificar:

- Docker Compose de produção.
- PHP e servidor web.
- MySQL 8.4.
- Redis.
- Workers e scheduler.
- Rede interna dos containers.
- Persistência dos dados.
- Healthchecks.
- Política de reinicialização.
- Limites de recursos.
- Consumo estimado de memória, CPU e armazenamento.
- Proxy reverso.
- Configuração de domínio e HTTPS.
- Isolamento em relação às demais aplicações.

Não alterar os serviços existentes do VetorOS, VetorSales, VetorLeads, VetorSmart ou ABrasilSistemas.

Não realizar implantação na VPS nesta etapa.

## 4. Configuração de produção

Preparar um modelo seguro de configuração contendo todas as variáveis necessárias, sem credenciais reais versionadas.

Validar:

- APP_ENV=production.
- APP_DEBUG=false.
- APP_KEY exclusiva.
- Cookies seguros.
- Sessões.
- HTTPS.
- Trusted proxies.
- Cache de configuração e rotas.
- Filas.
- Logs com rotação.
- Permissões dos diretórios.
- Proteção dos arquivos privados.
- SMTP.
- Remetente de e-mails.
- SPF, DKIM e DMARC.

Não gerar configurações fictícias como se estivessem operacionais.

## 5. Inicialização da plataforma

Validar a instalação a partir de um banco completamente vazio.

A instalação deve criar exclusivamente:

- Estrutura do banco.
- Catálogo dos nove módulos oficiais.
- Permissões necessárias.
- Configurações essenciais.
- Provedores de integração inicialmente indisponíveis.

Preparar um comando seguro e interativo para criação do primeiro RootAdmin, sem senha padrão e sem exposição de credenciais nos logs.

Nenhuma empresa, cliente, produto ou movimentação fictícia poderá ser criada automaticamente em produção.

## 6. Configuração comercial

Revisar o catálogo de aplicações no RootAdmin.

Cada módulo deverá permitir, conforme a arquitetura existente:

- Nome comercial.
- Descrição.
- Preço mensal.
- Disponibilidade comercial.
- Ativação e desativação.
- Dependências obrigatórias.
- Ordenação de apresentação.
- Visibilidade na página comercial.

Não definir preços definitivos sem autorização.

Validar o cadastro público com seleção de módulos, resolução de dependências e período de avaliação de 14 dias.

Validar também o cadastro de empresas realizado diretamente pelo RootAdmin, com seleção dos módulos necessários.

Não liberar aplicações sem configuração comercial válida.

## 7. Jornada completa do cliente

Executar uma validação de ponta a ponta:

1. Acesso à landing page.
2. Visualização das aplicações disponíveis.
3. Seleção dos módulos.
4. Resolução automática das dependências.
5. Apresentação do valor total configurado.
6. Cadastro da empresa e do responsável.
7. Confirmação de e-mail.
8. Início do período de avaliação.
9. Primeiro acesso.
10. Painel personalizado conforme os módulos contratados.
11. Utilização dos recursos contratados.
12. Alteração dos módulos pelo RootAdmin.
13. Expiração do período de avaliação.
14. Preservação dos dados após bloqueio e reativação.

Identificar o que já existe e o que realmente precisa de correção. Não reimplementar funcionalidades operacionais.

## 8. Backup e recuperação

Preparar procedimentos documentados para:

- Backup do MySQL.
- Backup dos arquivos persistentes.
- Proteção das configurações e chaves.
- Política de retenção.
- Restauração em ambiente isolado.
- Rollback da aplicação.
- Recuperação após falha de implantação.

Executar um teste real de restauração em ambiente local isolado.

Não considerar um backup válido sem comprovar sua recuperação.

## 9. Integrações Efí e Spedy

Utilizar o VetorOS como referência técnica, pois já possui integrações operacionais com esses provedores.

Nesta etapa:

- Identificar componentes e padrões reaproveitáveis.
- Verificar as diferenças entre os domínios.
- Preservar o isolamento por empresa.
- Manter a cobrança das assinaturas separada dos recebimentos dos assinantes.
- Revisar webhooks, idempotência e armazenamento de credenciais.
- Documentar os requisitos para homologação.

Não liberar emissão fiscal ou movimentações financeiras reais.

A integração com e-commerce permanece fora do escopo.

## 10. Revisão de experiência

Realizar uma última passagem visual nas telas públicas e privadas:

- Landing page.
- Catálogo de aplicações.
- Cadastro.
- Login.
- Recuperação de senha.
- Confirmação de e-mail.
- Dashboard.
- RootAdmin.
- Navegação dos módulos.
- Estados vazios.
- Modo claro e escuro.
- Responsividade.

Corrigir apenas problemas objetivos de usabilidade, legibilidade, inconsistência ou funcionamento.

Não iniciar uma reformulação visual completa.

## 11. Critérios de aceite

- Git consolidado e publicado no ramo correspondente.
- Imagem de produção compilada.
- Instalação limpa validada.
- Criação segura do primeiro RootAdmin.
- Jornada de cadastro validada.
- Modularidade preservada.
- Backup restaurado com sucesso.
- Checklist de infraestrutura completo.
- Nenhuma credencial versionada.
- Nenhum dado de demonstração em produção.
- Testes SQLite e MySQL aprovados.
- PHPStan, Pint, TypeScript, lint e build aprovados.
- Integrações não homologadas permanecem bloqueadas.

## 12. Relatório final

Gerar:

- `docs/OMNICHANNEL-13.md`
- `docs/PRODUCTION-DEPLOYMENT.md`
- `docs/PRODUCTION-CHECKLIST.md`
- `docs/BACKUP-RESTORE.md`

Atualizar executed.md com:

- Estado inicial e final do Git.
- Commits realizados.
- Funcionalidades verificadas.
- Correções efetuadas.
- Resultados dos testes.
- Evidências de restauração.
- Recursos necessários para produção.
- Configurações que dependem do responsável.
- Impedimentos reais.
- Parecer de prontidão.

Não iniciar a OMNICHANNEL-14 automaticamente.

Aguardar autorização para merge definitivo e implantação na VPS.
