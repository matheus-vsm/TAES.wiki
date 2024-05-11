# Esquemas de Mensagens dos Serviços
![menssagem](https://github.com/matheus-vsm/UniHouse/assets/165744550/827c554c-6ebf-45f8-b419-aa0c8a538c04)

***
# Interfaces dos Serviços
![Serviços Candidatos-Interface drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/5a053a2a-4ca5-4dee-ae1e-050118f562b9)

***
# Políticas e SLA's das Operações dos Serviços

## 1. Validar Imóvel

- **Política**: Os imóveis devem atender a critérios específicos para serem listados. Verificações incluem documentos e inspeções físicas.
- **SLA**: Resposta de validação dentro de 2 dias úteis após o envio completo dos dados do imóvel.
- **Disponibilidade**: 99.5% durante o horário comercial.
- **Tempo de resposta**: Resposta em até 72 horas para completar a validação.

## 2. Cadastrar Imóvel

- **Política**: Os proprietários devem fornecer detalhes completos do imóvel, incluindo fotos, preços e disponibilidade.
- **SLA**: Listagem do imóvel disponível dentro de 1 dia útil após a validação.
- **Disponibilidade**: 99.0% mensal.
- **Tempo de resposta**: Propriedade listada dentro de 24 horas após validação.

## 3. Atualizar Perfil Imóvel

- **Política**: Atualizações nas listagens de imóveis devem manter a precisão das informações.
- **SLA**: Atualizações processadas e refletidas na listagem dentro de 2 horas após a submissão.
- **Permissão de atualização:** Apenas os admins devem ter a permissão para alterar móveis e configurações avançadas. Os proprietários podem modificar apenas os próprios anúncios de imóveis.
- **Disponibilidade**: 99.0% mensal.
- **Tempo de resposta**: Atualizações refletidas em até 2 horas.

## 4. Buscar Imóvel

- **Política**: A busca por imóveis deve permitir filtros baseados em localização, preço, tipo, entre outros.
- **SLA**: Resultados da busca devem ser carregados em até 5 segundos em condições normais de operação.
- **Disponibilidade**: 99.99% mensal.
- **Tempo de resposta**: Resultados de busca disponíveis em até 5 segundos.

## 5. Agendar Visita

- **Política**: Visitas aos imóveis devem ser agendadas em horários convenientes para ambos, gestores e inquilinos.
- **SLA**: Confirmação do agendamento da visita dentro de 1 hora do pedido.
- **Disponibilidade**: 95.0% durante o horário comercial.
- **Tempo de resposta**: Confirmação do agendamento em até 1 hora.

## 6. Escolher Forma de Pagamento

- **Política**: Devem ser fornecidas opções de pagamento seguras e diversificadas.
- **SLA**: Confirmação do processamento do pagamento dentro de 10 minutos após a submissão da transação.
- **Disponibilidade**: 99.99% mensal.
- **Tempo de resposta**: Processamento de pagamento em até 10 minutos.

## 7. Realizar Propostas

- **Política**: A criação de propostas deve ser facilitada por meio de uma plataforma digital de negociação segura e transparente.
- **SLA**: Notificações sobre atualizações de status da proposta devem ser enviadas dentro de 30 minutos após qualquer alteração.
- **Disponibilidade**: 99.9% durante o horário comercial.
- **Tempo de resposta**: Notificações sobre propostas enviadas em até 30 minutos.

## 8. Realizar Contra-proposta

- **Política**: Contra-propostas devem ser claramente comunicadas e documentadas no sistema para garantir transparência.
- **SLA**: Contra-propostas devem ser entregues ao proponente original dentro de 1 dia útil.
- **Disponibilidade**: 99.9% durante o horário comercial.
- **Tempo de resposta**: Entrega de contra-propostas em até 1 dia útil.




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

