# Diagrama As Is
![AS IS](https://github.com/matheus-vsm/UniHouse/assets/65474084/36590286-f7f8-4f4f-8412-a69d66d55fbc)

# Diagramas To Be


### Diagrama Busca República

![Buscar República](https://github.com/matheus-vsm/UniHouse/assets/65474084/d125d5bb-9902-49b7-91d0-0694df163cf2)

#### Detalhamento
|  |  |
|-------------|-------------|
| Nome: | Seleciona Instituição pelo mapa |
| Dados de entrada: | Acesso ao mapa pelo aplicativo. |
| Detalhamento: | O usuário acessa o mapa interativo no aplicativo e pesquisa a sua instituição. |
| Dados de saída: | Retorna a instituição selecionada.|

|  |  |
|-------------|-------------|
| Nome: | Verifica Repúblicas próximas |
| Dados de entrada: | Instituição selecionada pelo Hóspede. |
| Detalhamento: | O sistema ou o usuário verifica a lista de repúblicas próximas à instituição selecionada e determina as opções disponíveis para escolha.|
| Dados de saída: | Lista de repúblicas próximas à instituição.|

|  |  |
|-------------|-------------|
| Nome: | Seleciona República adequada |
| Dados de entrada: | Opções de repúblicas disponíveis. |
| Detalhamento: | O usuário analisa as opções de repúblicas disponíveis, considerando fatores como localização, preço, avaliações e disponibilidade, para então escolher a mais adequada às suas necessidades. |
| Dados de saída: | República escolhida. |

***

### Diagrama Pagamento de aluguel

![Pagamento de aluguel](https://github.com/matheus-vsm/UniHouse/assets/65474084/68adabee-eaca-4dd0-bdfe-5bc4b7f4e2c2)

| Detalhamento de Tarefa |  |
|-------------|-------------|
| Nome     | Avaliação imóvel|
| Dados de entrada:      | Pedido do proprietário do novo imóvel       |
| Detalhamento:     | Ao requisitar o novo imóvel no app, com as informações necessárias, o imóvel será avaliado pela nossa equipe (Via visita presencial ou Online) para decidir incluir o imóvel no app. Sendo aprovado, será atualizado no nosso sistema o novo imóvel e, após isso, o proprietário receberá a confirmação ou a rejeição do pedido. |
| Dados de saída:      | Contrato assinado e o incremento de hóspedes no app      |

***

### Diagrama Cadastrar Imóvel

![Cadastrar Imóvel](https://github.com/matheus-vsm/UniHouse/assets/65474084/0ff967c0-6ab9-4157-893e-7bd85a7f2a4a)

| Detalhamento de Tarefa |  |
|-------------|-------------|
| Nome     | Negociação      |
| Dados de entrada:      | República escolhida pelo hóspede       |
| Detalhamento:     | Nesse processo, é  realizado a negociação entre o possível hóspede com o proprietário do imóvel. Haverá o contato do hóspede com o proprietário, via presencial ou online, discutindo as  regras dos locais, preços, disponibilidade do cômodo, ou seja, todas as informações necessárias para o cliente decidir entre começar a morar no imóvel ou não. Caso decida continuar, o proprietário irá mandar/entregar o contrato e, após preenchido, será atualizado no app a ocupação de mais uma pessoa no local e a pessoa poderá ocupar o local conforme for combinado.  |
| Dados de saída:      | Novo imóvel no sistema     |

***

### Diagrama Agendar visita

![Agendar Visita](https://github.com/matheus-vsm/UniHouse/assets/65474084/18101197-9bdb-4d80-a89d-c9d68790c997)

| Detalhamento de Tarefa |  |
|-------------|-------------|
| Nome     | Pagamento de aluguel|
| Dados de entrada:      | Método de pagamento escolhido pelo inquilino       |
| Detalhamento:     | O processo inicia com o inquilino selecionando a forma de pagamento desejada para o aluguel. Com base nessa escolha, o sistema solicita ao inquilino que insira os dados necessários para o método de pagamento escolhido. Após a inserção dos dados, o sistema realiza uma transação de débito com o banco ou a entidade de pagamento correspondente. Um ponto de decisão verifica se o pagamento foi aceito. Se aceito, o processo segue para a conclusão, e o status de pagamento é atualizado no sistema. Se não, medidas adicionais devem ser tomadas, o que não está representado neste diagrama.  |
| Dados de saída:      | Status do pagamento (aceito ou rejeitado)     |

***

### Diagrama Negociação

![Negociação (1)](https://github.com/matheus-vsm/UniHouse/assets/65474084/5900be78-2fa5-47b1-9ebd-b21785dea72c)

| Detalhamento de Tarefa |  |
|-------------|-------------|
| Nome     | Pagamento de aluguel|
| Dados de entrada:      | Método de pagamento escolhido pelo inquilino       |
| Detalhamento:     | O processo inicia com o inquilino selecionando a forma de pagamento desejada para o aluguel. Com base nessa escolha, o sistema solicita ao inquilino que insira os dados necessários para o método de pagamento escolhido. Após a inserção dos dados, o sistema realiza uma transação de débito com o banco ou a entidade de pagamento correspondente. Um ponto de decisão verifica se o pagamento foi aceito. Se aceito, o processo segue para a conclusão, e o status de pagamento é atualizado no sistema. Se não, medidas adicionais devem ser tomadas, o que não está representado neste diagrama.  |
| Dados de saída:      | Status do pagamento (aceito ou rejeitado)     |



