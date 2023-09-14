Welcome to the portfolio wiki!


## Escopo do projeto
O software a ser desenvolvido possibilitará: 
- Cadastro e controle de Clientes; 
- Cadastro e controle de funcionários; 
- Controle de agendamentos e serviços realizados; 
- Controle de pagamentos: registro de método de pagamento; 
- Cálculo e relatórios das comissões de pagamento a funcionários, de acordo com período definido pelo usuário; 
- Relatórios de pagamentos recebidos para controle bancário; 

## Contexto 
O software será utilizado no dia a dia do salão de beleza pelos funcionários e/ou secretário(a) para controle dos agendamentos e registro dos pagamentos, após realização do serviço. Além disso, o responsável pelo financeiro do estabelecimento terá acesso elevado para retirada dos relatórios de comissões, pagamentos recebidos e custos dos serviços. 

## Restrições 
Não está contido no escopo do projeto: 
- Controle de estoque de produtos para utilização nos serviços prestados; 
- Controle do estoque de produtos disponíveis para venda aos clientes; 
- Validação automatizada dos pagamentos recebidos; 
- Controle de contas a pagar e a receber. 

## Diagramação
### Modelo C4
![image](https://github.com/mateusadd/portfolio/assets/81190849/8eb3baa4-8fae-46fd-975f-f654753de196)

#### Casos de Uso
![image](https://github.com/mateusadd/portfolio/assets/81190849/0a1cce5c-6430-42fa-af57-feb922636f9f)

### Sequência - Agendamento
![image](https://github.com/mateusadd/portfolio/assets/81190849/8b1af1b8-73c4-401b-84d9-7775b7800556)

### Sequência - Adicionar Pagamento
![image](https://github.com/mateusadd/portfolio/assets/81190849/af905eb8-72fd-4c67-b969-dd6cd07d596a)

### Sequência - Retirar Relatório
![image](https://github.com/mateusadd/portfolio/assets/81190849/b5a2292e-afcf-48e5-a78e-f7da5f7c1063)

### Classes
![image](https://github.com/mateusadd/portfolio/assets/81190849/fa861ea9-61e3-406a-811c-f88547471230)

### Modelo de Persistência
![image](https://github.com/mateusadd/portfolio/assets/81190849/fbc08c4e-5d4d-460f-a33b-fb1b7765a48c)





## Requisitos do Projeto
### Requisitos Funcionais
1 - O usuário deve cadastrar novos clientes detalhando nome e telefone​  
2 - Ao cadastrar um cliente, deve ser possível marcá-lo como funcionário​  
3 - O usuário deve cadastrar os funcionários detalhando nome e telefone​  
4 - O usuário deve cadastrar os serviços prestados, detalhando nome, preço e comissão aplicada (%)​  
5 - O usuário deve criar agendamentos de acordo com a demanda dos clientes​  
6 - Ao registrar um agendamento, caso o cliente correspondente for um funcionário, o sistema deve aplicar um desconto de 30% ao serviço realizado​  
7 - Os agendamentos devem incluir data, horário, cliente, serviço e funcionário responsável​  
8 - O sistema deve permitir que o atendente registre o método de pagamento usado para cada serviço prestado.​  
9 - Os métodos de pagamento devem incluir dinheiro, cartão de crédito, cartão de débito e pix​  
10 - O sistema deve fornecer a capacidade de gerar relatórios de atendimentos com base em um período específico.​  
11 - Os relatórios de atendimento devem incluir detalhes como data, cliente, serviço, funcionário responsável e método de pagamento.​  
12 - Deve ser possível gerar relatórios de comissões com base no período desejado e no profissional. Os relatórios de comissões devem mostrar o valor de comissão para cada serviço realizado, bem como o valor total das comissões no período​  
13 - O sistema deve permitir que o usuário selecione um período e um método de pagamento específicos para gerar relatórios de pagamentos.​  
14 - Os relatórios de pagamentos devem mostrar uma lista de transações correspondentes ao período e método selecionados.​  

### Requisitos Não Funcionais
1 - A interface do sistema deve ser fácil de usar, tendo atualizações dinâmicas conforme as informações são alteradas, sendo intuitiva para o usuário​  
2 - O sistema deve estar sempre disponível, para que agendamentos possam ser registrados a qualquer momento. Essencialmente durante o período de atendimento, para registrar os pagamentos.​  
3 - Deve haver backup regular para proteger os dados contra perda ou corrupção.  
