# VETORML-10 — Homologação operacional e calibração da inteligência

## Objetivo

Consolidar o VetorML como serviço centralizado de inteligência da infraestrutura ABrasilSistemas, preparando sua utilização real pelo VetorLeads em Shadow Mode, sem interferência nas operações comerciais.

## 1. Consolidar o estado atual

- Ler o relatório VETORML-09.2 e verificar o estado efetivo dos serviços em produção.
- Conferir commits locais, imagens, migrations, backups e healthchecks.
- Verificar se existem alterações não versionadas.
- Revisar os commits quanto à presença de credenciais, tokens, mensagens reais ou dados sensíveis.
- Sincronizar os commits aprovados com os respectivos repositórios remotos, sem force push.
- Resolver a pendência ambiental do GD no ambiente de testes, sem alterar desnecessariamente a imagem de produção.
- Revogar a credencial temporária de homologação anterior quando não for mais necessária.

Não reconstruir funcionalidades já concluídas.

## 2. Calibrar a busca híbrida

Criar um benchmark versionado com pelo menos 150 perguntas, distribuídas entre:

- Perguntas operacionais com resposta documentada.
- Perguntas ambíguas.
- Perguntas incompletas.
- Perguntas fora do escopo do VetorLeads.
- Perguntas sobre funcionalidades inexistentes.
- Perguntas com erros ortográficos e abreviações.
- Perguntas semanticamente próximas de funcionalidades existentes.
- Tentativas de manipulação das instruções e recuperação de informações de outros tenants.

Incluir obrigatoriamente os casos identificados na VETORML-09.2.

Separar os conjuntos de calibração e avaliação final, evitando ajustar o motor diretamente sobre o conjunto final.

Avaliar:

- Precisão da recuperação.
- Relevância das evidências.
- Taxa de abstenção correta.
- Falsos positivos.
- Cobertura das perguntas respondíveis.
- Latência p50 e p95.

Não reduzir limiares indiscriminadamente para aumentar a quantidade de respostas.

Critérios iniciais propostos:

- Pelo menos 90% de respostas pertinentes nas perguntas respondíveis.
- Pelo menos 95% de abstenções corretas nas perguntas fora de escopo.
- Nenhum vazamento entre tenants.
- Nenhuma evidência apresentada como válida quando incompatível com o produto consultado.

Caso os critérios não sejam atingidos, documentar os resultados reais e as limitações.

## 3. Preparar tenant de homologação

Criar um procedimento seguro e idempotente para provisionar um tenant exclusivo de homologação no VetorLeads.

O tenant deverá:

- Permanecer separado do tenant 1.
- Não gerar cobrança.
- Não participar dos indicadores comerciais globais, quando aplicável.
- Não receber campanhas reais.
- Não disparar mensagens externas automaticamente.
- Possuir credencial exclusiva e restrita no VetorML.
- Permitir desativação e limpeza controlada.

Não criar contas externas, conectar números reais ou configurar caixas de e-mail sem autorização e credenciais fornecidas pelo responsável.

## 4. Homologação integrada

Enquanto os recursos externos não estiverem disponíveis, executar testes com fixtures e simulação dos adaptadores existentes.

Validar o fluxo:

1. Recebimento da mensagem.
2. Persistência no VetorLeads.
3. Criação da avaliação Shadow.
4. Processamento pela fila.
5. Classificação no VetorML.
6. Persistência da decisão.
7. Correlação por mensagem.
8. Marcação humana de spam ou restauração.
9. Encaminhamento idempotente do feedback.
10. Atualização dos indicadores.
11. Exportação do dataset.

Testar também mensagens duplicadas, indisponibilidade do VetorML, falhas de rede, eventos fora de ordem, retentativas e concorrência.

Diferenciar explicitamente testes simulados de testes reais.

## 5. Observabilidade operacional

Validar os mecanismos existentes antes de adicionar novos componentes.

Garantir visibilidade sobre:

- Mensagens elegíveis para classificação.
- Avaliações processadas.
- Avaliações pendentes.
- Falhas e retentativas.
- Decisões inconclusivas.
- Classificações degradadas.
- Feedback humano recebido.
- Latência.
- Consumo de CPU, RAM e armazenamento.
- Crescimento das filas.

Utilizar a infraestrutura existente. Não adicionar Grafana, Prometheus ou outros serviços sem necessidade comprovada.

## 6. Preparar o piloto real

Preparar o procedimento de ativação controlada do Shadow Mode exclusivamente para o tenant 1, sujeito à autorização posterior.

O piloto deverá:

- Processar somente novas mensagens elegíveis.
- Não responder automaticamente.
- Não excluir mensagens.
- Não mover mensagens para spam.
- Não alterar leads ou oportunidades.
- Não executar ações comerciais.
- Não utilizar IA generativa paga.
- Possuir mecanismo imediato de suspensão.
- Respeitar minimização de dados, retenção e isolamento.

Preparar limites operacionais, estratégia de amostragem e critérios de interrupção.

Não ativar o piloto nesta execução.

## 7. Restrições

- Não iniciar treinamento supervisionado.
- Não integrar outros produtos Vetor nesta fase.
- Não baixar novos modelos sem justificativa técnica.
- Não criar novos microserviços.
- Não realizar alterações destrutivas em produção.
- Não utilizar dados reais em datasets versionados no Git.
- Não realizar deploy de novas alterações sem apresentar os resultados e solicitar autorização.

## 8. Entrega

Gerar o relatório `gateway/vetorml/docs/VETORML-10.md` contendo:

- Estado inicial e final.
- Commits e sincronização remota.
- Resultados dos testes.
- Benchmark antes e depois da calibração.
- Matriz de erros e falsos positivos.
- Consumo de recursos.
- Evidências da homologação simulada.
- Evidências da homologação real, caso autorizada e viável.
- Recursos externos ainda necessários.
- Procedimento de ativação e suspensão do piloto.
- Pendências efetivas.

Atualizar o registro de execução conforme o padrão existente, distinguindo implementação concluída, homologação simulada e homologação real.

Não declarar a etapa integralmente homologada enquanto existirem bloqueios de validação real.
