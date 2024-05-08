# Esquemas de Mensagens dos Serviços
![Serviços Candidatos-Mensagem drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/1c8d4ff3-902c-4eb5-b149-46b92ca7de60)

***
# Interfaces dos Serviços
![Serviços Candidatos-Interface drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/e0f1250e-962f-4880-bf90-c40f141e09c2)

***
# Políticas e SLA's das Operações dos Serviços

### 1. Serviço de Busca de Imóveis
- **Objetivo:** Fornecer uma resposta rápida e confiável para buscas de imóveis.
- **Desempenho:** O tempo de resposta para a busca de imóveis não deve exceder 3 segundos em 95% das requisições.
- **Disponibilidade:** 99.5% uptime mensal, excluindo janelas de manutenção programada.

### 2. Serviço de Cadastro de Imóveis
- **Objetivo:** Permitir o cadastro eficiente e seguro de novos imóveis no sistema.
- **Desempenho:** O processo de cadastro deve completar-se em menos de 5 segundos para 90% das operações.
- **Disponibilidade:** 99% uptime mensal.

### 3. Serviço de Agendamento de Visitas
- **Objetivo:** Facilitar o agendamento de visitas de forma eficiente e flexível.
- **Desempenho:** Confirmação de agendamento deve ser processada dentro de 2 segundos em 95% das requisições.
- **Disponibilidade:** 99.5% uptime mensal.

### 4. Serviço de Pagamento
- **Objetivo:** Garantir a segurança e a confiabilidade nas transações de pagamento.
- **Desempenho:** Transações de pagamento devem ser processadas em menos de 4 segundos para 99% das transações.
- **Disponibilidade:** 99.9% uptime mensal, dada a alta criticidade das operações financeiras.

### 5. Serviço de Negociação de Aluguel
- **Objetivo:** Oferecer um canal de comunicação eficaz e confiável para negociações de aluguel.
- **Desempenho:** Mensagens dentro da plataforma de negociação devem ser entregues em menos de 1 segundo em 99% das interações.
- **Disponibilidade:** 99.5% uptime mensal.

### Políticas de SLA
- **Monitoramento e Relatórios:** O desempenho e a disponibilidade de cada serviço serão monitorados continuamente. Relatórios serão gerados mensalmente e revisados para garantir a conformidade com os SLAs.
- **Penalidades por Não Conformidade:** Em caso de não cumprimento dos SLAs estabelecidos, penalidades podem incluir créditos para o serviço ou descontos em renovações, dependendo da severidade e do impacto do descumprimento.
- **Revisão e Ajuste dos SLAs:** Os SLAs serão revisados anualmente ou conforme necessário para refletir as mudanças na tecnologia, demandas do mercado e feedback dos usuários.


***
# Diagramas UML (Classe) dos Serviços
![uml](https://github.com/matheus-vsm/UniHouse/assets/65474084/140dc992-ff7d-47d5-a9db-32f7fd064b64)

