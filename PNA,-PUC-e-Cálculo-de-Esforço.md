# TABELA PNA E PUC 

![image](https://github.com/matheus-vsm/UniHouse/assets/89606222/2f733c40-7959-4cda-a27f-d2711a33bace)

## ESPECIFICAÇÃO

### Tipo de Interação:

| UC                 | Regras de Negócio |
|--------------------|-------------------|
| Cadastrar Imóvel   | - Devido à necessidade de o proprietário utilizar uma interface gráfica para inserir informações detalhadas e gerenciar o anúncio do imóvel, o que inclui lidar com critérios de elegibilidade e verificação. |
| Busca República    | - . |
| Agendar Visita     | - . |
| Realizar Negociação | - . |
| Realizar Pagamento | - . |

### Regras de negócio:

| UC                 | Regras de Negócio |
|--------------------|-------------------|
| Cadastrar Imóvel   | - Elegibilidade de Cadastro: Apenas proprietários com imóvel disponível para república podem cadastrar.<br>- Cancelamento automático: República cancelada se não verificada em 2 meses.<br>- Formulário Completo: Informações completas necessárias para cadastro. |
| Busca República    | - Detalhes do Imóvel: Incluir informações detalhadas, como fotos, descrição, preço, e condições de aluguel.<br>- Atualização em Tempo Real: Mostrar apenas repúblicas disponíveis.<br>- Visualização de Resultados: Listar repúblicas que atendem aos critérios de busca. |
| Agendar Visita     | - Disponibilidade para Visita: Permitir definição de horários pelo proprietário.<br>- Confirmação de Agendamento: Confirmar reserva e notificar as partes. |
| Realizar Negociação | - Preço pré-estabelecido: Proprietário deve ter um preço base.<br>- Propostas de Aluguel: Permitir propostas do hóspede.<br>- Conclusão da Negociação: Negociação concluída com acordo e geração de contrato. |
| Realizar Pagamento | - Métodos de Pagamento: Oferecer métodos seguros e confiáveis.<br>- Confirmação de Pagamento: Gerar confirmação de recebimento.<br>- Política de Atraso de Pagamento: Notificação e penalidades para o devedor. |

### Entidades:

| UC                 | Regras de Negócio |
|--------------------|-------------------|
| Cadastrar Imóvel   | - . |
| Busca República    | - . |
| Agendar Visita     | - . |
| Realizar Negociação | - . |
| Realizar Pagamento | - . |

### Tipos de manipulação:

| UC                 | Descrição                                                    | Categoria        |
|--------------------|--------------------------------------------------------------|------------------|
| Cadastrar Imóvel   | Criar/Cadastrar imóvel no aplicativo                          | Criar            |
| Busca República    | Ler/buscar repúblicas próximas                               | Ler              |
| Agendar Visita     | Leitura de horários disponíveis e atualização dos horários de visitas | Ler e atualizar |
| Realizar Negociação | Leitura de dados dos imóveis, proprietário e hóspede          | Ler              |
| Realizar Pagamento | Leitura dos dados de pagamento e atualização das vagas disponíveis | Ler e atualizar |


## Calculo de Esforço

* Esforço Total: 550 horas
* Prazo (dias úteis): 14 dias úteis
* Custo Total ($): 8,500.00
* Isso leva em consideração uma equipe de 5 membros trabalhando 8 horas por dia e um valor de 70$ por hora de trabalho.
