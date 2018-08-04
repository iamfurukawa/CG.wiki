## Introdução

Bem vindo ao repositório do trabalho de Computação Gráfica "Game of Boat"!


Nesta seção serão fornecidas algumas informações básicas sobre o projeto, como uma descrição sobre os elementos do jogo e o seu objetivo.

## Informações sobre o projeto:

O jogo contém os seguintes objetos na cena:
* O oceano, que é considerado o "chão" do jogo;
* A skybox, com um sol no horizonte e iluminação ambiente;
* Um barco controlado pelo jogador (barco 1);
* Um barco inimigo que realiza movimentos pré-calculados, no caso, as curvas de bézier (barco 2);
* Um vulcão (com tonalização phong e textura);
* Um dragão (estático);
* O Shrek (objeto articulado animado);
* Um chão com grama (objeto simples com textura) para o Shrek e o dragão;
* Uma bússola, exibida no canto inferior esquerdo da tela. Note que o norte da bússola sempre aponta para o barco 2;
* Três câmeras diferentes:
  * A primeira câmera apresenta uma visão em terceira pessoa do barco 1
  * A segunda câmera apresenta uma visão de cima do barco 1;
  * A terceira câmera mostra uma visão de outra cena que possui o modelo animado do Shrek e o dragão.
<html><br></html>

Além dos objetos, foram inseridos alguns outros elementos no jogo, tais como:
* Músicas;
* Tela de início do jogo, que explica o objetivo e os controles, além de possuir um botão para iniciar o jogo;
* User Interface (UI):
  * No canto esquerdo inferior, é exibida bússola;
  * No canto esquerdo superior, é exibido o tempo restante e a pontuação.

## Objetivo do Jogo
O objetivo do jogo é controlar o barco 1 e colidir 10 vezes com o barco 2 em, no máximo, 1 minuto. 

Cada vez que a colisão ocorrer, o barco 2 irá sumir e reaparecer em outra localização aleatória, continuando seu movimento. 

Como dito anteriormente, o norte da bússola aponta para o barco 2, tornando ela essencial para conseguir localizar o barco 2 durante a jogo.


Ao atingir o número de colisões necessárias (ou mais) dentro do tempo limite, o jogador vence. Caso o tempo se esgote ou o barco 1 chegue muito perto do vulcão, o jogador perde.


## Outras informações
Para obter informações mais detalhadas sobre o desenvolvimento do projeto, acesse as páginas das [Fases de Desenvolvimento](https://github.com/iamfurukawa/CG/wiki/Fases-de-Desenvolvimento) na wiki.


Para saber como executar e jogar o Game of Boat, acesse a página "[Como executar e jogar!](https://github.com/iamfurukawa/CG/wiki/Como-executar-e-jogar!)" na wiki.
