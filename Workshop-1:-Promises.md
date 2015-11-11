### Objetivo
Apresentar e exercitar a aplicação do conceito de Promises em Javascript.

### O Exercício 
[jsFiddle](https://jsfiddle.net/v1dcjtvt/3/)  
  
A sua tarefa é fazer com que o **coelho** - inicialmente em um bloco azul - atravesse os blocos passando pelo caminho destacado até chegar ao seu destino - o outro bloco azul. Para tanto, o desenvolvedor deve utilizar os métodos de movimento pertencentes ao objeto global **bunny** descritos a seguir:

Método  | Parâmetros | Retorno| Descrição
------------- | ------------- | ------------- | -------------
**.moveUp(_callback_)**  | **callback [_Function_]**: Função executada quando o movimento termina | Objeto Promise | Move 1 bloco para cima
**.moveDown(_callback_)** | **callback [_Function_]**: Função executada quando o movimento termina | Objeto Promise | Move 1 bloco para baixo
**.moveRight(_callback_)** | **callback [_Function_]**: Função executada quando o movimento termina | Objeto Promise | Move 1 bloco para direita
**.moveLeft(_callback_)** | **callback [_Function_]**: Função executada quando o movimento termina | Objeto Promise | Move 1 bloco para esquerda

### Exemplo de Movimento
`bunny.moveRight(function () {
     // após o movimento...
   })`

### Detalhes Importantes
* A tarefa é **SIMPLES**. Esqueça algoritmos de otimização, melhor caminho, caixeiro-viajante... É só fazer o coelho andar!
* Os métodos de movimento acima são **assíncronos**.
* Não vale usar quaisquer outros métodos que não sejam os apresentados acima para mover o coelho.
* Lib de Promises utilizada: [Q.js](https://github.com/kriskowal/q)

### Extra!
Para quem desejar ir um pouco mais longe, preparei mais uma tarefa: o coelho deve **comer a cenoura** no bloco [4,2] e, em seguida, em qualquer bloco, **defecar**. Os métodos disponíveis para essa tarefa extra são descritos a seguir:

Método  | Parâmetros: _callback_ | Retorno| Descrição
------------- | ------------- | ------------- | -------------
**.eatCarrot(_callback_)**  | **callback [_Function_]**: Função executada após a ingestão da cenoura. Essa função possui como parâmetro o objeto **poop**, que deve ser passado como parâmetro para a função **defecate** | Objeto Promise (resolvido com o objeto **poop**) | Come a cenoura e resulta em um cocô.
**.defecate(_poop_, _callback_)** | **poop[_Object_]**: Cocô a ser defecado <br> **callback [_Function_]**: Função executada quando a cagada termina | Objeto Promise | Move 1 bloco para baixo

### Resultado Esperado
Somente o [resultado](http://vhk.me/workshops-js/promises/), pois o código iremos discutir no workshop.