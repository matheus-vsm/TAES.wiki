# Diagrama - As Is
![AS IS drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/31d6c82d-536e-4543-8d54-ea24ad1296b0)

***
# Diagramas - To Be

### Diagrama - Cadastrar Imóvel

![Cadastrar Imóvel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/3879c0af-15cb-4088-a0bf-e993a0246048)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Cadastra Imóvel |
| Dados de entrada: |  Informações do imóvel fornecidas pelo proprietário, incluindo localização, tamanho, número de quartos, comodidades, fotos, preço, entre outros. |
| Detalhamento: | O processo pelo qual o proprietário insere as informações do imóvel no sistema. Sendo o preenchimento de um formulário online e o upload de imagens. |
| Dados de saída: | Imóvel cadastrado no sistema, pronto para ser avaliado. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Avalia Imóvel Cadastrado                               |
| Dados de entrada:   | Imóvel cadastrado com informações e imagens.            |
| Detalhamento:       | Uma análise crítica do imóvel é feita para determinar se ele atende aos padrões e requisitos do serviço. Envolve a verificação de qualidade, segurança, localização e adequação do preço.                   |
| Dados de saída:     | Decisão de aprovação ou reprovação do imóvel, junto com feedback.           |

|                     | |
|---------------------|----------------------------------------|
| Nome:               | Atualiza Repúblicas Disponíveis.                                  |
| Dados de entrada:   | Decisão de aprovação do imóvel.                                   |
| Detalhamento:       | Se o imóvel é aprovado, ele é adicionado à lista de repúblicas disponíveis no sistema. Atualizando o banco de dados.      |
| Dados de saída:     | Lista atualizada de repúblicas disponíveis.                       |

|                     ||
|---------------------|-------------------------------------------------|
| Nome:               | Monta e Envia Avaliação                                                     |
| Dados de entrada:   |  Informações do imóvel, decisão e talvez razões para reprovação.                              |
| Detalhamento:       | Preparação de um relatório de feedback que é enviado ao proprietário, informando sobre o resultado da avaliação.                           |
| Dados de saída:     | Feedback ou relatório de avaliação enviado ao proprietário.|

|                     ||
|---------------------|----------------------------------|
| Nome:               | Recebe Avaliação                                        |
| Dados de entrada:   | Feedback ou relatório de avaliação do imóvel.            |
| Detalhamento:       | O hospedeiro recebe a avaliação do seu imóvel. Se a avaliação for negativa, o hospedeiro pode precisar tomar medidas para atender às exigências antes de uma nova avaliação.           |
| Dados de saída:     | |

***
### Diagrama - Busca República

![Buscar República drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/9ed2ccc1-5ff6-45e5-9906-a7ba3d60c35f)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Seleciona Instituição pelo Mapa |
| Dados de entrada: | Acesso ao mapa pelo aplicativo. |
| Detalhamento: | O usuário acessa o mapa interativo no aplicativo e pesquisa a sua instituição. |
| Dados de saída: | Retorna a instituição selecionada.|

|  |  |
|-------------|-------------|
| Nome: | Verifica Repúblicas Próximas |
| Dados de entrada: | Instituição selecionada pelo Hóspede. |
| Detalhamento: | O sistema ou o usuário verifica a lista de repúblicas próximas à instituição selecionada e determina as opções disponíveis para escolha.|
| Dados de saída: | Lista de repúblicas próximas à instituição.|

|  |  |
|-------------|-------------|
| Nome: | Seleciona República Adequada |
| Dados de entrada: | Opções de repúblicas disponíveis. |
| Detalhamento: | O usuário analisa as opções de repúblicas disponíveis, considerando fatores como localização, preço, avaliações e disponibilidade, para então escolher a mais adequada às suas necessidades. |
| Dados de saída: | República escolhida. |

***
### Diagrama - Agendar Visita

![Agendar Visita drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/129e1a51-8313-47b1-8a0f-91888fc7e7d9)

#### Detalhamento
|                     ||
|---------------------|-------------------------------------|
| Nome:               | Retorna a agenda com os horários disponíveis do proprietário       |
| Dados de entrada:   | Pedido do hospedeiro para agendar uma visita                       |
| Detalhamento:       | Busca no banco de dados a agenda do proprietário e retorna os horários disponíveis |
| Dados de saída:     | Agenda com horários disponíveis para agendamento da visita         |

|                     ||
|---------------------|----------------------------------------|
| Nome:               | Seleciona algum horário disponível na agenda                   |
| Dados de entrada:   | Agenda com horários disponíveis                               |
| Detalhamento:       | O hóspede escolhe e reserva um horário da tabela de disponibilidade para visitar o imóvel|
| Dados de saída:     | Horário reservado para a visita                               |

|                     |                                                 |
|---------------------|-------------------------------------------------|
| Nome:               | Realiza a visita                                |
| Dados de entrada:   | Confirmação da visita e endereço do imóvel      |
| Detalhamento:       | O hospedeiro visita e conhece a república no horário marcado|
| Dados de saída:     | Impressões da visita                            |

|                     ||
|---------------------|-----------------------------|
| Nome:               | Atualiza a agenda do proprietário                             |
| Dados de entrada:   | Horário selecionado pelo hospedeiro                           |
| Detalhamento:       | Inclusão do horário da visita na agenda do proprietário       |
| Dados de saída:     | Agenda do proprietário atualizada com a nova visita agendada  |

***
### Diagrama - Negociação

![Negociação drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/714ec3f0-c67c-4504-8824-d2252d04ac01)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Apresentar Valor de Aluguel |
| Dados de entrada: | Informações sobre o imóvel e condições de aluguel. |
| Detalhamento: | O Proprietário apresenta ao Hóspede o valor solicitado de aluguel. |
| Dados de saída: | Valor de aluguel proposto. |

|  |  |
|-------------|-------------|
| Nome: | Realizar Proposta |
| Dados de entrada: | Valor de aluguel apresentado. |
| Detalhamento: | Caso o Hóspede não concorde com o valor apresentado, ele sugere um novo valor para o aluguel. |
| Dados de saída: | Proposta de valor para negociação com o Proprietário. |

|  |  |
|-------------|-------------|
| Nome: | Realizar Contra-Proposta |
| Dados de entrada: | Proposta inicial do Proprietário e proposta subsequente do Hóspede. |
| Detalhamento: | O Proprietário, após receber a proposta do Hóspede, decide se aceita ou se apresenta uma contra-proposta. |
| Dados de saída: | Nova proposta ou aceitação da contraproposta. |

|  |  |
|-------------|-------------|
| Nome: | Gerar Contrato |
| Dados de entrada: | Acordo sobre o valor de aluguel. |
| Detalhamento: | Com base no acordo, o sistema gera um contrato. |
| Dados de saída: | Contrato de aluguel gerado. |

|  |  |
|-------------|-------------|
| Nome: | Assina Contrato |
| Dados de entrada: | Contrato de aluguel gerado. |
| Detalhamento: | O hóspede e proprietário revisam e assinam o contrato. |
| Dados de saída: | Contrato assinado. |

|  |  |
|-------------|-------------|
| Nome: | Contrato Assinado |
| Dados de entrada: | Contrato de aluguel assinado. |
| Detalhamento: | Atualiza o banco de dados sobre o novo hospede. |
| Dados de saída: | |

***
### Diagrama - Pagamento de Aluguel

![Pagamento de aluguel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/1cb82c1e-8ea5-4319-8a65-65dddbd748c4)


#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Escolhe Forma de Pagamento |
| Dados de entrada: | Opções disponíveis de pagamento. |
| Detalhamento: | O usuário seleciona a forma de pagamento para o aluguel dentre as opções fornecidas pelo sistema. |
| Dados de saída: | Forma de pagamento escolhida pelo usuário. |

|  |  |
|-------------|-------------|
| Nome: | Solicita Dados |
| Dados de entrada: | Forma de pagamento escolhida. |
| Detalhamento: | O sistema solicita ao usuário que insira as informações necessárias para processar o pagamento conforme a forma escolhida. |
| Dados de saída: | Dados necessários para efetuar o pagamento. |

|  |  |
|-------------|-------------|
| Nome: | Insere Dados de Pagamento |
| Dados de entrada: | Dados solicitados pelo sistema. |
| Detalhamento: | O usuário preenche os campos requeridos com as informações de pagamento. |
| Dados de saída: | Dados de pagamento preenchidos pelo usuário. |

|  |  |
|-------------|-------------|
| Nome: | Realiza Débito com o Banco |
| Dados de entrada: | Dados de pagamento confirmados pelo usuário. |
| Detalhamento: | Com as informações fornecidas, o sistema inicia o processo de pagamento junto à instituição financeira responsável. |
| Dados de saída: | Confirmação de transação bancária iniciada. |

|  |  |
|-------------|-------------|
| Nome: | Pagamento Aceito |
| Dados de entrada: | Confirmação da instituição financeira. |
| Detalhamento: | O sistema aguarda a resposta da instituição financeira. Se o pagamento for bem-sucedido e confirmado pelo banco, o processo é concluído. Se houver um erro ou recusa, o usuário será solicitado a inserir novamente os dados ou escolher outra forma de pagamento. |
| Dados de saída: | Status do pagamento como aceito ou recusado. |
