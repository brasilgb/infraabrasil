# VETORML-09.2 — Resolução definitiva das pendências técnicas

## Diretriz principal

Não iniciar uma nova fase, não repetir auditorias já realizadas e não produzir apenas outro relatório de pendências.

Executar efetivamente as implementações restantes da VETORML-09 e VETORML-09.1.

Bloqueios relacionados a credenciais, contas externas ou autorização de produção não devem impedir a conclusão das atividades independentes.

## 1. Correlação por mensagem — prioridade absoluta

Investigar por que esta funcionalidade permanece pendente desde as execuções anteriores.

Identificar a causa raiz e implementar a solução definitiva.

Garantir a associação entre mensagem original, tenant, canal, decisão do VetorML e feedback humano.

Contemplar eventos anteriores e posteriores à classificação, concorrência, duplicidade, retentativas e isolamento entre tenants.

Reutilizar a estrutura existente. Não criar uma segunda arquitetura de feedback.

Implementar e executar os testes necessários.

## 2. Dataset versionado

Implementar efetivamente a preparação e exportação reproduzível do dataset.

Garantir:

- Versionamento.
- Rastreabilidade dos exemplos.
- Curadoria.
- Deduplicação.
- Minimização de dados pessoais.
- Isolamento por tenant.
- Separação entre sinais implícitos e exemplos aprovados.
- Separação entre treinamento, validação e teste por grupos de conversas.

Utilizar dados sintéticos para validar o funcionamento enquanto não houver dados reais autorizados.

Não iniciar treinamento.

## 3. Indicadores administrativos

Concluir a validação dos indicadores existentes utilizando dados de teste representativos.

Validar os cálculos diretamente contra os registros persistidos.

Garantir que os indicadores apresentem corretamente ausência de dados, decisões inconclusivas, feedbacks pendentes, erros e métricas de qualidade.

Não criar outro painel administrativo.

## 4. Ambiente segregado de homologação

Verificar a possibilidade de provisionar um tenant exclusivo de homologação, sem interferir nos tenants comerciais.

Preparar uma credencial restrita para consultas à API híbrida do VetorML, utilizando os mecanismos de autenticação existentes.

Não expor credenciais em relatórios, logs ou Git.

Validar as 23 perguntas anteriormente utilizadas através da API híbrida efetiva.

Investigar o falso positivo identificado na avaliação lexical.

Não alterar os limiares globalmente apenas para corrigir um exemplo isolado.

## 5. Integrações externas

Preparar completamente o fluxo de homologação de e-mail e WAHA.

Identificar objetivamente os recursos externos necessários:

- Conta de e-mail de teste.
- Configurações IMAP/SMTP necessárias.
- Sessão WAHA isolada.
- Número remetente de teste.
- Identificação do tenant segregado.

Caso algum recurso não esteja disponível, registrar o bloqueio específico e continuar as demais implementações.

Não utilizar contas comerciais reais sem autorização.

## 6. Imagens Docker candidatas

Após concluir as implementações:

- Executar as suítes completas.
- Construir as imagens candidatas do VetorLeads e VetorML.
- Identificar imagens por SHA do commit.
- Validar healthchecks e readiness.
- Validar migrations em ambiente descartável, quando aplicável.
- Preparar rollback.
- Consolidar os commits locais.

Não realizar push ou deploy sem autorização.

## 7. Restrições

- Não ativar o tenant institucional ID 1.
- Não processar mensagens reais.
- Não executar treinamento.
- Não habilitar IA generativa.
- Não executar ações comerciais automáticas.
- Não integrar outras aplicações Vetor.
- Não iniciar VETORML-10.
- Não adicionar dependências desnecessárias.

## 8. Critérios obrigatórios de entrega

A execução deverá entregar:

- Correlação por mensagem implementada e testada.
- Dataset versionado implementado e testado.
- Indicadores administrativos validados.
- Imagens Docker candidatas construídas.
- Commits locais consolidados.
- Ambiente segregado preparado, quando possível.
- Avaliação híbrida executada ou bloqueio específico comprovado.

Gerar o relatório `gateway/vetorml/docs/VETORML-09.2.md`.

Para cada pendência não resolvida, apresentar a causa raiz, a evidência técnica, a tentativa realizada e o recurso necessário para desbloqueio.

Não repetir genericamente as pendências dos relatórios anteriores.

Priorizar código funcional, testes e evidências de execução em vez de documentação extensa.
