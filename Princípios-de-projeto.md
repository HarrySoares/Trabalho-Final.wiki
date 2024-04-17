# Princípios de projeto

Os princípios de projeto implementados nesse software foram:

# Responsabilidade única
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/responsabilidade.jpeg)


Este trecho exemplifica o princípio de responsabilidade única porque a classe ComentarioSimples tem uma única responsabilidade, que é fornecer a descrição de um comentário simples.

# Aberto/Fechado
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/abertofechado.jpeg)

O princípio Aberto/Fechado é ilustrado aqui, pois você pode estender o comportamento de Comentario sem modificar seu código existente. Por exemplo, você pode criar novos decoradores para adicionar funcionalidades adicionais aos comentários sem alterar a implementação de ComentarioSimples.

# Substituição de Liskov
![](https://github.com/HarrySoares/Trabalho-Final/blob/main/liskov.jpeg)

Ao herdar de ComentarioDecorator, ComentarioPrioritarioDecorator respeita o princípio da substituição de Liskov, pois pode ser usado no lugar de Comentario sem afetar a funcionalidade do programa.