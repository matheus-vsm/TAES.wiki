# Esquemas de Mensagens dos Serviços
![menssagem](https://github.com/matheus-vsm/UniHouse/assets/165744550/827c554c-6ebf-45f8-b419-aa0c8a538c04)

***
# Interfaces dos Serviços
![Serviços Candidatos-Interface drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/5a053a2a-4ca5-4dee-ae1e-050118f562b9)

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
- **Permissão de alteração:** Apenas os admins devem ter a permissão para alterar móveis e configurações avançadas. Os proprietários podem modificar apenas os próprios anúncios de imóveis.



***
# Diagramas UML (Classe) dos Serviços
## Diagrama Serviço Validar Imóvel
![Serviços Candidatos-Classe Validar imovel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/1dd03558-c59f-4369-b4c4-7357d7130e9f)

## Diagrama Serviço Imóvel
![Serviços Candidatos-Classe Imóvel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/31371f3c-c5d3-4a22-abfc-6fff2b9b356b)

## Diagrama Serviço Agendar Visita
![Serviços Candidatos-Classe Agendar Visita drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/f601f38d-6de2-4e90-9a75-258f8d6bde17)

## Diagrama Serviço Negociação
![Serviços Candidatos-Classe Negociação drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/111eaf56-18b0-4860-a5f7-24ab6231ba3f)

## Diagrama Serviço Pagamento
![Serviços Candidatos-Classe Pagamento drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/3918be18-eb9d-4efa-8836-f2a721d6ca80)

