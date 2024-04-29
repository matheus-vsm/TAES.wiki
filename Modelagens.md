# Diagrama - As Is
![AS IS drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/31d6c82d-536e-4543-8d54-ea24ad1296b0)

***
# Diagramas - To Be

### Diagrama - Login/Cadastro Hóspede

![TO BEs-Login_Cadastro Hóspede drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/20741b98-912e-4db8-9234-20190e88d665)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Acessa a Plataforma |
| Dados de entrada: | Busca pelo Site em seu navegador. |
| Detalhamento: | Processo pelo qual o hóspede realiza a pesquisa pelo Site em seu navegador para acessar a plataforma. |
| Dados de saída: | Hóspede acessando o Site. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Solicita os dados para login |
| Dados de entrada:   | E-mail Universitário e senha. |
| Detalhamento:       | Processo pelo qual o hóspede realiza login na plataforma. |
| Dados de saída:     | Usuário logado na plataforma. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Solicita os dados e e-mail universitário para cadastro |
| Dados de entrada:   | Nome completo, CPF, E-mail Universitário, senha, CEP, endereço, número de celular. |
| Detalhamento:       | Processo pelo qual o hóspede realiza cadastro na plataforma. |
| Dados de saída:     | Processo para o usuário inserir esses dados. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Insere dados |
| Dados de entrada:   | Nome completo, CPF, E-mail Universitário, senha, CEP, endereço, número de celular. |
| Detalhamento:       | Processo pelo qual o hóspede insere dados para cadastro na plataforma. |
| Dados de saída:     | Usuário cadastrado na plataforma. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Verifica dados e se e-mail universitário existe |
| Dados de entrada:   | E-mail Universitário. |
| Detalhamento:       | Processo pelo qual a UniHouse verifica se o e-mail inserido existe como um e-mail aluno da universidade. |
| Dados de saída:     | Retorna se o e-mail universitário inserido existe ou não. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Envia e-mail de verificação de e-mail universitário |
| Dados de entrada:   | E-mail Universitário existente. |
| Detalhamento:       | Processo pelo qual a UniHouse envia um E-mail para o E-mail universitário fornecido, para verificação. |
| Dados de saída:     | E-mail verificado ou não. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Usuário Cadastrado |
| Dados de entrada:   | E-mail Universitário verificado. |
| Detalhamento:       | Processo pelo qual o Hóspede é cadastrado na plataforma. |
| Dados de saída:     | Usuário cadastrado na plataforma como um Hóspede. |

***
### Diagrama - Cadastrar Imóvel

![TO BEs-Cadastrar Imóvel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/17d013c8-a251-4008-ab0d-e0845eb0e964)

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
### Diagrama - Cadastro Horário Visita

![TO BEs-Cadastro Horário Visita drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/2bdcc503-b5b6-4e47-89b7-d6a76b41fd64)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Insere datas e horários disponíveis para agendamento de visita |
| Dados de entrada: | Proprietário com seu imóvel cadastrado na plataforma. |
| Detalhamento: | Processo pelo qual o proprietário preenche na plataforma, suas datas e horários que estão disponíveis para o hóspede agendar uma visita no seu imóvel. |
| Dados de saída: | Agenda de visita preenchida. |

|                     |                                              |
|---------------------|-------------------------------------------|
| Nome:               | Armazena dados inseridos para retornar quando um hóspede quiser agendar visita no local |
| Dados de entrada:   | Dados fornecidos pelo proprietário |
| Detalhamento:       | Processo pelo qual a UniHouse armazena os dados preenchidos pelo proprietário |
| Dados de saída:     | Agenda de Visita Preenchida |

***
### Diagrama - Buscar imóvel

![TO BEs-Buscar Imóvel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/b5ed69cf-43c7-4fc0-b3d2-19df593e2e04)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Seleciona Instituição pelo Mapa |
| Dados de entrada: | Acesso ao mapa pelo aplicativo. |
| Detalhamento: | O usuário acessa o mapa interativo no aplicativo e pesquisa a sua instituição para encontrar os imóveis próximos. |
| Dados de saída: | Retorna a instituição selecionada.|

|  |  |
|-------------|-------------|
| Nome: | Verifica Imóveis Próximas |
| Dados de entrada: | Instituição selecionada pelo Hóspede. |
| Detalhamento: | O sistema ou o usuário verifica a lista de Imóveis próximos à inst ituição selecionada e determina as opções disponíveis para escolha.|
| Dados de saída: | Lista de Imóveis próximos à instituição.|

|  |  |
|-------------|-------------|
| Nome: | Seleciona Imóveis Adequada |
| Dados de entrada: | Opções de Imóveis disponíveis. |
| Detalhamento: | O usuário analisa as opções de Imóveis disponíveis, considerando fatores como localização, preço, avaliações e disponibilidade, para então escolher a mais adequada às suas necessidades. |
| Dados de saída: | Imóvel escolhida. |

***
### Diagrama - Agendar Visita

![TO BEs-Agendar Visita drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/927e1cf8-4251-41d6-87f4-80df2f576da1)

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
| Detalhamento:       | O hóspede escolhe e reserva um horário da tabela de disponibilidade para visitar o imóvel |
| Dados de saída:     | Horário reservado para a visita                               |

|                     |                                                 |
|---------------------|-------------------------------------------------|
| Nome:               | Realiza a visita                                |
| Dados de entrada:   | Confirmação da visita e endereço do imóvel      |
| Detalhamento:       | O hospedeiro visita e conhece a república no horário marcado |
| Dados de saída:     | Impressões da visita                            |

|                     ||
|---------------------|-----------------------------|
| Nome:               | Atualiza a agenda do proprietário                             |
| Dados de entrada:   | Horário selecionado pelo hospedeiro                           |
| Detalhamento:       | Inclusão do horário da visita na agenda do proprietário       |
| Dados de saída:     | Agenda do proprietário atualizada com a nova visita agendada  |

***
### Diagrama - Negociação

![TO BEs-Negociação drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/6a532901-f76a-451a-b5e7-54cb0e34d9ec)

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

![TO BEs-Pagamento de Aluguel drawio](https://github.com/matheus-vsm/UniHouse/assets/81196224/544bc16c-e4f3-4cd6-9f74-1324c09e58df)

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
