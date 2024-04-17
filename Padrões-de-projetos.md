# Padrões de projetos

Nesse trabalho implementamos alguns padrões de projetos, com cada um com sua devida importância para a funcionalidade do aplicativo:

# Strategy

 O padrão Strategy permite definir uma família de algoritmos, encapsule cada um deles e os torne intercambiáveis. No nosso caso, cada método de pagamento (PagamentoPix, PagamentoCartao, PagamentoPayPal e PagamentoCartaoDebito) representa um algoritmo específico para processar o pagamento, e a classe PagamentoActivity utiliza esses algoritmos de forma intercambiável, dependendo da opção selecionada pelo usuário.

Ao utilizar o padrão Strategy, conseguimos isolar a lógica de cada método de pagamento em classes separadas, tornando o código mais modular e fácil de entender. Além disso, conseguimos adicionar novos métodos de pagamento sem modificar o código existente na PagamentoActivity, apenas criando novas classes que implementam a interface Pagamento (ou qualquer interface que você tenha definido para representar os métodos de pagamento).
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/strategy.jpeg)

# Factory

 O padrão Factory Method abstrai a criação de objetos, permitindo que o cliente (neste caso, a MainActivity) crie objetos sem precisar saber a lógica específica de criação. Isso promove um baixo acoplamento entre o código cliente e as classes de implementação.

Ao usar o Factory Method, podemos adicionar facilmente novos tipos de telas (por exemplo, uma nova tela de configurações, uma tela de histórico de pedidos, etc.) sem alterar a MainActivity. Cada nova tela teria sua própria fábrica concreta que implementa a interface TelaFactory, adicionando uma nova classe e sem modificar o código existente.

![](https://github.com/HarrySoares/Trabalho-Final/blob/main/factory.jpeg)

# Observer

O padrão Observer foi implementado para permitir que a CardapioActivity seja notificada sobre mudanças no carrinho de compras representado pela classe CarrinhoObservable.

CarrinhoObservable mantém uma lista de observadores (CarrinhoObserver) e fornece métodos para adicionar e remover observadores. O método notifyObservers é chamado sempre que há uma mudança no carrinho, percorrendo a lista de observadores e chamando o método update de cada um.

A CardapioActivity implementa a interface CarrinhoObserver. No método onCreate, ela se registra como um observador do CarrinhoObservable. Quando um item é adicionado ao carrinho, a CardapioActivity notifica o CarrinhoObservable e passa os itens selecionados. Quando o CarrinhoObservable chama o método update, a CardapioActivity é notificada e cria um intent para iniciar a CarrinhoActivity, passando os itens selecionados como extras.
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/observer.jpeg)

# Decorator

O padrão Decorator foi utilizado para adicionar funcionalidades extras aos objetos de comentário dinamicamente em tempo de execução. Isso permite a adição de novas funcionalidades, como marcar comentários como prioritários, sem modificar a implementação das classes base de comentário. Essa abordagem mantém a coesão dos objetos de comentário, oferecendo uma interface transparente para o cliente e promovendo a reutilização de código em diferentes contextos.
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/decorator.jpeg)

# Adapter

O padrão Adapter com o RecyclerView foi utilizado para exibir listas de dados de forma eficiente e flexível em um aplicativo Android. Isso resultou em uma melhor experiência do usuário e desempenho geral do aplicativo, aproveitando as vantagens de reutilização de views, desempenho aprimorado, facilidade de implementação, flexibilidade e funcionalidades adicionais oferecidas por esse padrão.
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/adapter.jpeg)



