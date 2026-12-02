VETORLEADS — Ajustes da homologação e gaveta lateral de ajuda

Trabalhe no projeto gateway/vetorleads, dentro da infra-abrasil. Leia o AGENTS.md, confira o estado do Git e localize as implementações atuais da ajuda, da extensão e do processamento de prospects. Faça alterações pontuais, reaproveite os componentes e serviços existentes e valide localmente sem Docker, usando o ambiente Laravel/MariaDB do projeto.

1. Ajuda em gaveta lateral direita

Ao clicar em Ajuda ou usar a busca de ajuda, abra uma gaveta à direita com o conteúdo contextual da tela. Preserve a busca, o atalho Ctrl+K, os links internos do manual e a edição do manual no RootAdmin.

A gaveta deve ser não modal. Evite backdrop, bloqueio de rolagem global e captura de foco que impeça trabalhar na página. Em desktop, a abertura da gaveta deve reorganizar o espaço disponível para manter menus, formulários e ações clicáveis, inclusive os botões fixos e rodapés de formulário. O conteúdo da gaveta deve ter rolagem própria.

Em telas estreitas, use um painel recolhível que preserve a busca, o artigo e a posição de leitura ao ser recolhido. Mantenha o formulário e seus valores durante abrir, fechar ou consultar outro artigo. Inclua botão Fechar com rótulo acessível, suporte a teclado e devolva o foco ao controle que abriu a ajuda quando fizer sentido.

Aceite: abra um formulário, preencha um campo, abra a ajuda contextual e navegue pelo manual. Com a gaveta aberta em desktop, continue digitando, altere um seletor e use a ação de salvar. Repita por teclado e valide a navegação em tela estreita. Nenhum campo deve perder valor ao abrir ou recolher a ajuda.

2. Captação e processamento de prospects

Na homologação do tenant 1, a extensão importou 23 capturas. O lote para Vetor OS incluiu ainda um prospect fictício, totalizando 24 registros. O resultado foi 0 no CRM, 21 não elegíveis, 2 possíveis duplicidades, 1 pendência e 0 falhas. Vários registros exibiram “Produto incompatível” por falta de validação empresarial. A extensão também importou um registro chamado “Resultados”, apontado como possível duplicata de uma empresa.

- Corrija a extração para ignorar cabeçalhos e elementos de interface. Valide a estrutura do resultado capturado e os campos de identificação disponíveis. Cubra a regressão com um exemplo que contenha o cabeçalho “Resultados” e uma empresa válida.
- Revise o par “Resultados” e “Emibê Assistência Técnica de Celulares”. Confira as evidências usadas para sinalizar a duplicidade e cubra o caso com um teste. Preserve a identificação de duplicidades legítimas e o vínculo idempotente com leads existentes. Não descarte capturas automaticamente.
- Diferencie “Validação empresarial pendente”, “Revisão comercial pendente”, “Dados insuficientes” e “Produto incompatível” de acordo com os resultados reais do backend. Exiba o motivo e a ação seguinte na lista e, quando já forem conhecidos, antes da confirmação individual. Use a mesma regra de elegibilidade no processamento individual e em lote.
- Esclareça os estados “Analisado” e “Aguardando processamento”. A interface deve indicar qual etapa concluiu e o que ainda falta para entrar no CRM.
- Investigue se “Processar leads” agenda a validação empresarial que é pré-requisito do CRM. Reproduza o caso Smart Workshop - Azenha com dados controlados. Confirme se “Validar empresa” enfileira a consulta e como o resultado volta para a tela. Se a validação puder ser agendada pelo fluxo assistido, reaproveite as filas existentes e mostre o andamento. Para casos que realmente exijam ação humana, apresente uma ação direta junto do motivo.
- Preserve os critérios de validação. O processamento assistido não deve enviar mensagens, iniciar campanhas ou consumir créditos de IA.

Aceite: importe uma empresa válida e um cabeçalho de interface. Apenas a empresa deve aparecer na lista. Processe um lote com uma empresa apta, uma pendente e uma duplicata real. Verifique a entrada da apta no CRM, o motivo da pendente e a identificação da duplicata. Reprocesse e confirme que não houve duplicação nem envio. A partir do lead apto, crie uma proposta em rascunho.

3. Dashboard e navegação RootAdmin

- No mesmo período e com os mesmos filtros, o cartão mostrou 0 leads qualificados e o funil mostrou 1. Confira as consultas e o recorte de cada indicador. Se ambos representam a mesma métrica, corrija a divergência. Se representam situação atual e progressão, explicite isso nos rótulos. Valide com um lead que já avançou para venda.
- No RootAdmin, “Ir ao dashboard” levou de volta ao painel administrativo. Confira o destino esperado por perfil. Se o destino for a visão geral administrativa, alinhe rótulo e navegação ao comportamento real. Valide com RootAdmin e usuário do tenant, preservando as permissões atuais.

4. Entrega

Execute os testes focados de captura, qualificação, processamento e deduplicação, além do build do frontend. Valide a gaveta no navegador em desktop, mobile e por teclado. Registre a causa confirmada de cada problema, os arquivos alterados, os comandos executados, seus resultados e as pendências reais. Use dados controlados para a jornada comercial e mantenha commit, push e deploy fora desta rodada.


5. Validações complementares

- Central de mensagens: com uma mensagem [HOMOLOG], confirme a entrada pelo canal, a busca e o filtro. Teste arquivar e voltar à Entrada, marcar como spam e recuperar, mover para a Lixeira e restaurar. Confirme em qual pasta o item reaparece após cada operação. Repita com e-mail e WhatsApp se ambos estiverem disponíveis. Corrija o que falhar.
- WhatsApp no RootAdmin: confira se a tela distingue o horário da última consulta do horário da última atividade da sessão. Valide com uma sessão conectada e outra desconectada em ambiente controlado.
- Tenant 1: confirme se “Sem plano (legado)” e “Assinatura não informada” são estados esperados. Verifique se o acesso comercial segue a regra desse estado antes de propor alterações.
- Jornada comercial: o aceite atual termina no rascunho. Complete um cenário controlado com envio a um destinatário de teste autorizado, visualização, aceite e registro da venda. Confirme o histórico no CRM e a atualização dos indicadores.
