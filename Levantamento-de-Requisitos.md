# **Lista Requisitos Priorizados**
### Lista principal de Requisitos (Conjunto)
### Compra
1. O usuário pode visualizar o resumo do pedido. - RF
2. O usuário pode visualizar e escolher o método de pagamento. - RF
3. O usuário deve passar por uma verificação de segurança para realizar a compra (feita em python). - RNF
4. O usuário deve poder visualizar se há alguma taxa adicional sobre o produto. - RF
5. O usuário receberá um e-mail com todos os dados e detalhes de sua compra. - RNF
### Verificação
1. O usuário deve ter acesso a visualização de todos os pedidos já realizados. RF
2. O usuário pode cancelar o pedido se esse ainda não foi enviado. - RF
3. O software deve exibir notificações caso haja alterações no pedido. - RNF
4. O software deve permitir o usuário visualizar os dados do pedido - RNF
5. O usuário deve ser capaz de solicitar a devolução do produto em uma determinada quantidade de dias. - RF
### Pesquisa
1. O software deve fornecer opções de produtos parecidos com o interesse do usuário - RFN
2. O usuário deve ter a opção de poder filtrar pelo seus interesses, preços, marcas, entre outros - RF
3. O retorno da busca não deve demorar mais do que 1 segundo. - RF

## Compra
Número do requisito | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
:-------- | :----- | :------ | :------ | :------ | :------ | :------
01 | O usuário pode visualizar o resumo do pedido. | RF | 1 | Baixo | Alta | Baixo |
02 | O usuário pode visualizar e escolher o método de pagamento. | RF | Nenhuma | Baixo | Alto | Baixo |
03 | O usuário deve passar por uma verificação de segurança para realizar a compra (feita em python). | RNF | 2 | Médio | Alto | Médio |
04 | O usuário deve poder visualizar se há alguma taxa adicional sobre o produto. | RF | Nenhuma | Baixo | Alto | Baixo |
05 | O usuário receberá um e-mail com todos os dados e detalhes de sua compra. | RNF | 2 | Alto | Alto | Baixo |
06 | O usuário deve ter acesso a visualização de todos os pedidos já realizados. | RF | Nenhuma | Alto | Alto | Baixo |
07 | O usuário pode cancelar o pedido se esse ainda não foi enviado. | RF | 2 | Alto | Alto | Médio |
08 | O software deve exibir notificações caso haja alterações no pedido. | RNF | 2 | Médio | Alto | Médio |
09 | O software deve permitir o usuário visualizar os dados do pedido | RNF | 2 | Médio | Alto | Baixo |
10 | O usuário deve ser capaz de solicitar a devolução do produto em uma determinada quantidade de dias. | RF | 2 | Alto | Alto | Médio |
11 | O software deve fornecer opções de produtos parecidos com o interesse do usuário | RNF | 1 | Alto | Alto | Baixo |
12 | O usuário deve ter a opção de poder filtrar pelo seus interesses, preços, marcas, entre outros. | RF | Nenhuma | Médio | Alto | Baixo |
13 | O software deve retornar a busca, não ultrapassando mais do que 1 segundo. | RNF | 1 | Alto | Alto | Alto |


## Verificação
## Pesquisa

# **Lista Sucinta dos Requisitos (Individuais)**
## **Calebe Ferreira**
### Compra
1. O usuário pode visualizar o resumo do pedido. - RF
2. O usuário pode escolher o método de pagamento. - RF
3. O usuário pode escolher o sistema de envio do produto. - RF
4. O usuário tem que passar por um processo de verificação de duas etapas para finalizar a compra. - RNF

### Verificação de pedidos
1. O usuário tem acesso a visualização de todos os pedidos já realizados. - RF
2. O usuário pode cancelar o pedido se esse ainda não foi enviado. - RF
3. O cliente deve receber notificações caso haja alterações sobre o pedido - RNF
4. O usuário pode solicitar a devolução do produto até 7 dias após seu recebimento. - RF

### Pesquisa
1. As pesquisas devem fornecer opções de produtos parecidos com seus interesses. - RNF 
2. O usuário deve ter a opção de filtrar pelo seus interesses, preços, cores entre outros. - RF
3. Quando o usuário inserir sua busca, deve retornar produtos parecidos  com o que ele escreveu. -RNF
4. O retorno da busca não deve demorar mais do que 1 segundo. - RNF

## **Lucca Dias**
### Compra

1. O usuário deve poder visualizar e escolher o método de pagamento - RF 
2. O máximo de informações possíveis sobre o produto deve ser exibida - RF 
3. O usuário deve passar por uma verificação de segurança para realizar a compra - RNF  
4. O usuário pode escolher local de retirada ou entrega do produto - RF

### Verificação de pedidos

1. O usuário pode visualizar todos os pedidos realizados no sistema, tanto já finalizados quanto em andamento - RF
2. Deve aparecer nos pedidos os detalhes da compra, assim como informações da entrega - RF
3. O usuário pode filtrar os pedidos realizados - RF
4. Notificações sobre alterações nos pedidos devem ser exibidas ao usuário - RF
5. O usuário pode, em uma situação onde o produto não saiu para entrega, realizar a mudança de endereço de entrega - RF
6. O usuário deve ser capaz de cancelar pedido antes da entrega - RF
7. Após a entrega, o usuário pode solicitar a devolução do produto, ou entrar em contato com a empresa para tal - RF

### Pesquisa

1. O usuário deve ser capaz de filtrar os produtos de acordo com seu interesse - RF
2. As pesquisas devem priorizar os itens especificados pelo usuário e pelo filtro - RNF
3. O retorno da busca deve ser o mais rápido possível - RNF
 

## **Mateus de Pasquali**
### Compra
1. O usuário após escolher o produto que irá adquirir deve selecionar o método adequado que queira realizar o pagamento - RF

2. Após selecionado o método de pagamento, será mostrado todos os detalhes da compra do usuário - RNF

3. Depois de o usuário ter verificado se todos os dados estão corretos ele será dirigido para a sessão de escolha de entrega e opções de frete - RNF

4. Verificado o frete, verificado o método de pagamento e os dados do produto, uma notificação de segurança sobre a compra é enviada ao usuário - RF

5. Por fim no e-mail cadastrado do usuário será enviado todo esse processo detalhado sobre a compra. - RF 

### Verificação de pedidos
1. O usuário possui dentro de nosso site, em sua área onde mostra seus dados e seus pedidos, tanto atuais quanto anteriores. - RF 

2. Em todos os seus pedidos, ele terá a visibilidade total sobre os dados de seus pedidos. - RF 

3. Em caso de alteração a um pedido, ele terá opções de entrar com nosso suporte técnico. - RNF

4. Em caso positivo para alterar um produto, um e-mail de notificação será emitido ao cliente. - RF 

5. Em caso caso de cancelamento de um pedido, o cliente terá o período antes do pagamento ou da entrega para realizar o cancelamento. - RF 

6. No caso do produto já ter sido entregue com defeito, erro com o produto que foi entregue foi errado ou insatisfação com o produto comprado, o cliente terá um prazo de 2 semanas para solicitar a devolução do produto e pedir correção por um novo. - RF


### Pesquisa
1. Na barra e setor de pesquisa, terá como o usuário filtrar pelo o que ele procura, ou caso ele queira, terá uma aba onde terão todos os filtros de 
   produtos e setores. | RF 

2. Em caso dele usar a opção de filtro pela barra de pesquisa de acordo com o que ele procura, a ferramenta de pesquisa deve priorizar aquilo que seja 
   mais próximo do que ele digite e filtre. | RNF 

3. Em caso de ele usar a opção de filtros por setores e produtos, a ferramenta de busca deve priorizar o que for selecionado pelo usuário. | RNF 


## **Nicolas Pinsdorf**
### Compra
1. O usuário pode escolher o método de pagamento 
2. O usuário pode escolher o método de envio do produto
3. O usuário deve saber se há alguma taxa sobre o produto (frete, frete internacional)
4. O usuário deve saber a etapa em que a entrega do produto se encontra 

### Verificação de pedidos
1. O usuário deve filtrar os pedidos realizados
2. O usuário deve poder cancelar o pedido 
3. O usuário deve receber e-mail/notificações sobre alterações na entrega
4. Na aba de pedidos no site o usuário deve visualizar dados do pedido

### Pesquisa
1. O usuário deve poder filtrar os produtos do site 
2. O retorno de uma pesquisa deve ser rápido possível, demorando menos que 1 segundo