## TABELA PNA E PUC 

![image](https://github.com/matheus-vsm/UniHouse/assets/89606222/dd75baaa-db1b-4a29-97c4-d1bfb89fd08b)


## ESPECIFICAÇÃO

### Tipo de Interação:

| UC                 | Tipo de Interação |
|--------------------|-------------------|
| Cadastrar Imóvel   | - Devido à necessidade de o proprietário utilizar uma interface gráfica para inserir informações detalhadas e gerenciar o anúncio do imóvel, o que inclui lidar com critérios de elegibilidade e verificação. |
| Busca República    | - O usuário realiza buscas utilizando filtros em uma interface e acessa detalhes completos dos imóveis. |
| Agendar Visita     | - Envolve a coordenação entre o potencial inquilino e o proprietário para definir horários disponíveis e confirmar agendamentos, tudo por meio de uma interface. |
| Realizar Negociação | - Compreende a discussão e a definição de termos contratuais entre o hóspede e o proprietário, além da geração de contratos através de uma interface gráfica. |
| Realizar Pagamento | - O usuário deve selecionar métodos de pagamento, inserir informações de pagamento e receber confirmações de transação, o que envolve uma série de etapas interativas. |

### Regras de negócio:

| UC                 | Regras de Negócio |
|--------------------|-------------------|
| Cadastrar Imóvel   | - Elegibilidade de Cadastro: Apenas proprietários com imóvel disponível para república podem cadastrar.<br>- Cancelamento automático: República cancelada se não verificada em 2 meses.<br>- Formulário Completo: Informações completas necessárias para cadastro. |
| Busca República    | - Detalhes do Imóvel: Retornar informações detalhadas, como fotos, descrição, preço, e condições de aluguel.<br>- Atualização em Tempo Real: Mostrar apenas repúblicas disponíveis.<br>- Visualização de Resultados: Listar repúblicas que atendem aos critérios de busca. |
| Agendar Visita     | - Disponibilidade para Visita: Permitir definição de horários pelo proprietário.<br>- Confirmação de Agendamento: Confirmar reserva e notificar as partes. |
| Realizar Negociação | - Preço pré-estabelecido: Proprietário deve ter um preço base.<br>- Propostas de Aluguel: Permitir propostas do hóspede.<br>- Conclusão da Negociação: Negociação concluída com acordo e geração de contrato. |
| Realizar Pagamento | - Métodos de Pagamento: Oferecer métodos seguros e confiáveis.<br>- Confirmação de Pagamento: Gerar confirmação de recebimento.<br>- Política de Atraso de Pagamento: Notificação e penalidades para o devedor. |

### Entidades:

| UC                 | Entidades |
|--------------------|-------------------|
| Cadastrar Imóvel   | - Envolve o imóvel, lá ficarão os dados cadastrais e imagens |
| Busca República    | - Manipula a entidade da república, incluindo filtros e parâmetros de busca como entidades separadas. |
| Agendar Visita     | - Envolve a visita e entidades relacionadas ao calendário e disponibilidade. |
| Negociação         | - Manipula o contrato de aluguel, além de informações de contato entre o estudante e o proprietário. |
| Realizar Pagamento | - Trata da transação de pagamento e envolve entidades relacionadas a métodos de pagamento e segurança. |

### Tipos de manipulação:

| UC                | Descrição                                       | Categoria              |
|--------------------|-------------------------------------------------|------------------------|
| Cadastrar Imóvel   | Criar/Cadastrar imóvel no aplicativo            | Criar                  |
| Busca República    | Ler/buscar repúblicas próximas                  | Ler                    |
| Agendar Visita     | Leitura de horários disponíveis e criação de agendamento | Criar e Ler           |
| Realizar Negociação| Ler dados dos imóveis, proprietário e hóspede e atualizar termos de negociação | Ler e Atualizar      |
| Realizar Pagamento | Ler dados de pagamento, criar transações de pagamento e atualizar disponibilidade de vagas | Criar, Ler e Atualizar |



## Calculo de Esforço

* Esforço Total: 576 horas
* Prazo (dias úteis): 14 dias úteis
* Custo Total (R$): 40.320,00
* Isso leva em consideração uma equipe de 5 membros trabalhando 8 horas por dia e um valor de 70$ por hora de trabalho.
