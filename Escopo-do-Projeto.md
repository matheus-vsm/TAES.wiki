## Modelo de História

| ID | Descrição de História | Funcionalidade |
|----|-----------------------|----------------|
| H1 | Como proprietário, eu posso verificar as contas pagas pelo hóspede, para realizar uma cobrança caso esteja devendo | Verificar contas do hóspede |
| H2 | Como proprietário, eu posso alterar informações do meu anúncio e manter atualizado para o hóspede | Alterar informações do anúncio |
| H3 | Como hóspede, eu posso solicitar extensão do prazo de pagamento, caso haja algum imprevisto | Solicitar extensão do prazo de pagamento |
| H4 | Como hóspede, eu posso notificar algum problema na residência, para o proprietário resolver | Notificar problemas na residência |  


## Product Backlog Inicial
| ID | Funcionalidade                 | Prioridade |
|----|--------------------------------|------------|
| 1  | Verificar contas do hóspede    | Média      |
| 2  | Alterar informações do anúncio | Alta       |
| 3  | Solicitar extensão do prazo de pagamento | Média |
| 4  | Notificar problemas na residência | Muito Alta |  




## Critérios de Aceite das Histórias
### H1: Verificação de Contas do Hóspede
Como proprietário, posso verificar as contas pagas pelo hóspede, para realizar uma cobrança caso esteja devendo.

#### Critérios de Aceitação
- O proprietário deve ter pelo menos um hóspede com atraso no pagamento para realizar a cobrança.
- O sistema notificará para o hóspede que foi requisitado o pagamento que deve ser realizado.

### H2: Atualização de Informações do Anúncio
Como proprietário, posso alterar informações do meu anúncio e mantê-las atualizadas para o hóspede.

#### Critérios de Aceitação
- O proprietário deve ter permissão para edição das informações do anúncio.
- O sistema deve validar as alterações realizadas pelo proprietário.
- O proprietário deve salvar as alterações, as quais ficarão no histórico de alterações do anúncio.

### H3: Extensão do Prazo de Pagamento
Como hóspede, posso solicitar extensão do prazo de pagamento, caso haja algum imprevisto.

#### Critérios de Aceitação
- O hóspede deve possuir uma conta em aberto para solicitar a extensão do prazo.
- O hóspede deve poder fornecer um motivo para a solicitação de extensão.
- Deve haver um processo claro e transparente para a análise da solicitação de extensão pelo proprietário.
- Em caso de aprovação, o sistema deve atualizar automaticamente o prazo de pagamento no perfil do hóspede.
- Os termos e condições de uma extensão de pagamento, incluindo possíveis taxas ou penalidades, devem ser claramente comunicados ao hóspede.

### H4: Notificação de Problemas na Residência
Como hóspede, posso notificar algum problema na residência, para o proprietário resolver.

#### Critérios de Aceitação
- O hóspede deve ter acesso fácil a uma funcionalidade que permita notificar problemas na residência através da plataforma ou aplicativo.
- O hóspede deve poder incluir detalhes sobre o problema e, se possível, anexar fotos ou vídeos como evidência.
- Deve haver um sistema de acompanhamento em que o hóspede possa verificar o status da resolução do problema.
- O hóspede deve ser notificado quando o problema for resolvido ou se houver atualizações significativas sobre a resolução do problema.
