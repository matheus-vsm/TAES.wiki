## TABELA PNA E PUC 

![image](https://github.com/matheus-vsm/UniHouse/assets/65474084/1bf77b27-a601-4ff0-b100-d10c2fe6a099)

# ESPECIFICAÇÃO


## Especificação das notas - Tipos de manipulação 

| UC                 | Descrição                                                    | Categoria        |
|--------------------|--------------------------------------------------------------|------------------|
| Cadastrar Imóvel   | Criar/Cadastrar imóvel no aplicativo                          | Criar            |
| Busca República    | Ler/buscar repúblicas próximas                               | Ler              |
| Agendar Visita     | Leitura de horários disponíveis e atualização dos horários de visitas | Ler e atualizar |
| Realizar Negociação | Leitura de dados dos imóveis, proprietário e hóspede          | Ler              |
| Realizar Pagamento | Leitura dos dados de pagamento e atualização das vagas disponíveis | Ler e atualizar |

Regras de negócio:

	Cadastrar imóvel
	- Elegibilidade de Cadastro: Apenas proprietários que possuem um imóvel disponível para cadastrar como uma república podem iniciar o processo de cadastro.
	- Cancelamento automático: A regra que exige que o sistema cancele automaticamente a listagem da república se exceder 2 meses desde a última verificação do imóvel é uma regra de negócio. Ela define uma ação específica do sistema baseada em uma condição temporal relacionada ao processo de negócio.
	- Completação do Formulário: O proprietário deve fornecer todas as informações necessárias para o cadastro, que incluem, mas não estão limitadas a, endereço, tamanho do imóvel e imagens.

	Busca República:
	- Detalhes do Imóvel: Cada listagem na busca deve incluir informações detalhadas, como fotos, descrição, preço, e condições de aluguel.
	 - Atualização em Tempo Real: As listagens de busca devem refletir o estado atual do banco de dados, mostrando apenas repúblicas disponíveis no momento da pesquisa.
	 - Visualização de Resultados: O sistema deve apresentar uma lista de repúblicas que correspondam aos critérios de busca do hóspede.

## Calculo de Esforço

Esforço Total (horas-homem): 550 horas
Prazo (dias úteis): Aproximadamente 13.75 dias úteis
Custo Total ($): $38,500.00
Isso leva em consideração uma equipe de 5 membros trabalhando 8 horas por dia e um valor de $70 por hora de trabalho.
