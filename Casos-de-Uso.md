
![Casos de Uso_gp](https://github.com/matheus-vsm/UniHouse/assets/65474084/f90a0565-8ee8-47c7-ab0a-a5f96c524718)

## Especificação Dos Casos de Usos

| Identificação | CSU01 - Cadastrar Imóvel |
|-------------|-------------|
| Função: | Cadastrar Imóvel do Proprietário |
| Atores: | Proprietário |
| Prioridade:| Alta |
| Pré-Condição: | Proprietário possuir um imóvel para cadastrar como uma república |
| Pós-Condição: | Proprietário ter o seu imóvel cadastrado como uma república |

#### Fluxo Principal
    1 - O Ator acessa o setor para cadastrar seu imóvel.
    2 - O Ator preenche as informações necessárias (como por exemplo: endereço, tamanho do imóvel, imagens, etc) e é enviado para analise.
    3 - Pré-analise é realizada com base nos dados preenchidos, e é marcada uma visita para verificar local.
    4 - Agendamento é bem sucedido e o imóvel é cadastrado na plataforma.

#### 1° Caso de Fluxo Alternativo
    1 - O Ator acessa o setor para cadastrar seu imóvel.
    2 - O Ator preenche as informações necessárias (como por exemplo: endereço, tamanho do imóvel, imagens, etc) e é enviado para analise.
    3 - Pré-analise é realizada com base nos dados preenchidos, e e não é aprovada para cadastro na plataforma.

#### 2° Caso de Fluxo Alternativo
    1 - O Ator acessa o setor para cadastrar seu imóvel.
    2 - O Ator preenche as informações necessárias (como por exemplo: endereço, tamanho do imóvel, imagens, etc) e é enviado para analise.
    3 - Pré-analise é realizada com base nos dados preenchidos, e e não é aprovada para cadastro na plataforma.
    4 - Agendamento é bem sucedido porém o imóvel não é aprovado para cadastro na plataforma.
***
<br>

| Identificação | CSU02 - Buscar República |
|-------------|-------------|
| Função: | Localizar as repúblicas próximas da instituição de ensino referida |
| Atores: | Hóspede |
| Prioridade:| Alta |
| Pré-Condição: | Estar matriculado em uma instituição de ensino para fazer a busca da república |
| Pós-Condição: | Encontrar e se interessar por uma república próxima de sua instituição |

#### Fluxo Principal
    1 - O Hóspede seleciona sua instituição no mapa.
    2 - É retornado para ele uma lista com as repúblicas mais próximas.
    3 - O Hóspede seleciona a república mais adequada para ele.
#### 1° Caso de Fluxo Alternativo
    1 - O Hóspede seleciona sua instituição no mapa.
    2 - Não possui nenhuma república próxima.
***
<br>

| Identificação | CSU03 - Agendar Visita |
|-------------|-------------|
| Função: | Hóspede agenda uma visita no local para verificação |
| Atores: | Hóspede |
| Prioridade:| Alta |
| Pré-Condição: | Ter encontrado uma república de interesse |
| Pós-Condição: | Ter um dia marcado para visitar essa república |

#### Fluxo Principal
    1 - O Hóspede consulta o dia e horário disponível.
    2 - O Hóspede seleciona o momento disponível que deseja.
    3 - A visita é marcada.
#### 1° Caso de Fluxo Alternativo
    1 - O Hóspede consulta o dia e horário disponível.
    2 - Não possui data disponível.
   
***
<br>

| Identificação | CSU04 - Realizar Negociação |
|-------------|-------------|
| Função: | Adicionar uma proposta para aluguel da república |
| Atores: | Hóspede e Proprietário |
| Prioridade:| Alta |
| Pré-Condição: | Ter realizado uma visita na república e ter gostado do local e já ter o interesse de aluga-la |
| Pós-Condição: | Atores terem entrado em um acordo para o pagamento do aluguel |

#### Fluxo Principal
    1 - O Proprietário apresenta um preço base para o Hóspede.
    2 - O Hóspede aceita o valor.
    3 - O Proprietário gera o contrato.
    4 - O Proprietário envia o contrato para o Hóspede.
    5 - O Hóspede assina o contrato.
#### 1° Caso de Fluxo Alternativo
    1 - O Proprietário apresenta um preço base para o Hóspede. 
    2 - O Hóspede não aceita o preço base.
    3 - O Hóspede e o Proprietário discutem sobre o valor mais adequado para ambos os lados.
    4 - O Hóspede e o Proprietário entram em um consenso.
    5 - O Proprietário gera o contrato.
    6 - O Proprietário envia o contrato para o Hóspede.
    7 - O Hóspede assina o contrato.

#### 2° Caso de Fluxo Alternativo
    1 - O Proprietário apresenta um preço base para o Hóspede. 
    2 - O Hóspede não aceita o preço base.
    3 - O Hóspede e o Proprietário discutem sobre o valor mais adequado para ambos os lados.
    4 - O Hóspede e o Proprietário não entram em um consenso.
    
***
<br>

| Identificação | CSU05 - Realizar Pagamento |
|-------------|-------------|
| Função: | Realizar o Pagamento do aluguel da república |
| Atores: | Hóspede |
| Prioridade:| Alta |
| Pré-Condição: | Ter um valor estabelecido pela negociação |
| Pós-Condição: | Ter sua república alugada |

#### Fluxo Principal
    1 - O Hóspede escolhe a forma de pagamento.
    2 - O Hóspede insere os dados solicitados para pagamento.
    3 - O aluguel é pago.
#### 1° Caso de Fluxo Alternativo
    1 - O Hóspede escolhe a forma de pagamento.
    2 - O Hóspede insere os dados solicitados para pagamento.
    3 - Os dados inseridos não são aceitos. 
***
<br>