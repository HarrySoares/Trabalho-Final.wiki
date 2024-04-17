# Padrões de projetos

Nesse trabalho implementamos alguns padrões de projetos, com cada um com sua devida importância para a funcionalidade do aplicativo:

# Strategy

 O padrão Strategy permite definir uma família de algoritmos, encapsule cada um deles e os torne intercambiáveis. No nosso caso, cada método de pagamento (PagamentoPix, PagamentoCartao, PagamentoPayPal e PagamentoCartaoDebito) representa um algoritmo específico para processar o pagamento, e a classe PagamentoActivity utiliza esses algoritmos de forma intercambiável, dependendo da opção selecionada pelo usuário.

Ao utilizar o padrão Strategy, conseguimos isolar a lógica de cada método de pagamento em classes separadas, tornando o código mais modular e fácil de entender. Além disso, conseguimos adicionar novos métodos de pagamento sem modificar o código existente na PagamentoActivity, apenas criando novas classes que implementam a interface Pagamento (ou qualquer interface que você tenha definido para representar os métodos de pagamento).

# Factory

 O padrão Factory Method abstrai a criação de objetos, permitindo que o cliente (neste caso, a MainActivity) crie objetos sem precisar saber a lógica específica de criação. Isso promove um baixo acoplamento entre o código cliente e as classes de implementação.

Ao usar o Factory Method, podemos adicionar facilmente novos tipos de telas (por exemplo, uma nova tela de configurações, uma tela de histórico de pedidos, etc.) sem alterar a MainActivity. Cada nova tela teria sua própria fábrica concreta que implementa a interface TelaFactory, adicionando uma nova classe e sem modificar o código existente.

# Observer

Observer para permitir que a CardapioActivity (observador) seja notificada sobre mudanças no carrinho de compras (observável), representado pela classe CarrinhoObservable.
