## Atividade 4 (A4) - Entrega: 08/08
**Requisitos básicos:**

Contendo pelo menos:
- Dois objetos carregados de arquivos
- Cinco objetos no total
- Dois movimentos distintos

Uso de pelo menos:
- Uma curva de bézier
- Textura em algum modelo obj
- Textura em algum objeto simples
- Shader próprio com cálculo de iluminação phong (em shader próprio)
- Duas posições distintas de câmeras
- Alguma iteração do usuário (teclado ou mouse)
- Um objeto articulado (uso movimento relativo)
<html><br></html>

**Requisitos extras:**
- Detecção de colisão;
- Mais objetos, texturas, shaders, cameras, etc ...

# Material utilizado!
**Bibliotecas:**
1. [DDSLoader](https://gist.github.com/brett19/13c83c2e5e38933757c2) Auxiliar para a biblioteca MTLLoader;
2. [JQuery](https://jquery.com/download/) Para facilitar a manipulação da DOM e musica;
3. [MTLLoader](https://threejs.org/docs/#examples/loaders/MTLLoader) Carregar objetos com textura;
4. [Sky](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Sky.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o céu;
5. [Water](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Water.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o mar;
6. **\*novo\*** [FBXLoader](https://threejs.org/examples/js/loaders/FBXLoader.js) Para carregar modelos .fbx
7. **\*novo\*** Um objeto **.fbx**, o Shrek!

# O que foi realizado?

Nesta fase, para cumprir todos os requisitos básicos do projeto, no nosso caso, só era necessário inserir mais um tipo de movimento, inserir uma textura em um objeto simples e um objeto articulado. Os outros requisitos já haviam sido cumpridos nas **fases anteriores**.

1. Para o novo tipo de movimento, escolhemos fazer o barco rotacionar para a direção do seu movimento;
2. A textura foi aplicada no novo objeto simples, que é o chão criado para o Shrek e o dragão ficarem;
3. Por fim, o objeto articulado escolhido foi o Shrek (modelo **.fbx** animado).

# Todos os requisitos foram atendidos?
Sim (Bom 99% D:)! E para mostrar isso, abaixo há uma lista indicando todos os requisitos finais e como foram cumpridos:


* Dois objetos carregados de arquivos - o jogo possui um total de seis objetos carregados de arquivos, sendo eles:
  * O barco 1;
  * O barco 2;
  * O vulcão;
  * O dragão;
  * O Shrek;
  * A bússola;
* Cinco objetos no total - Requisito já atendido acima;
* Dois movimentos distintos - O barco 1 (controlado pelo jogador) move-se em todas as direções e também rotaciona para mudar o seu sentido quando se movimenta. E o barco 2 que realiza 3 curvas de bézier;
* Uma curva de bézier - O barco 2 (barco inimigo) realiza o seu movimento a partir de 3 curvas de bézier definidas;
* Textura em algum modelo obj - Possuímos texturas nos dois barcos e no vulcão (todos são obj);
* Textura em algum objeto simples - O chão onde o dragão e o Shrek ficam é um objeto simples com textura de grama;
* Shader ~próprio~ com cálculo de iluminação phong - O vulcão utiliza o shader com modelo de iluminação phong (O 1% que falta);
* Duas posições distintas de câmeras: Possuímos três câmeras distintas:
  * A câmera '1' mostra uma visão em terceira pessoa do barco 1;
  * A câmera '2' mostra uma visão de cima do barco 1;
  * A câmera '0' mostra a cena com o Shrek e o dragão;
* Alguma iteração do usuário (teclado ou mouse) - O barco 1 pode ser controlado pelas teclas W/A/S/D e as câmeras podem ser alternadas apertando '1', '2' ou '0';
* Um objeto articulado (uso de movimento relativo) - O modelo .fbx do Shrek é um objeto articulado que possui animação. E a bússola se rotaciona baseada na movimentação do barco 2.





# Foi feito algo a mais que o requisitado?
**Sim! :D**


Além de alguns objetos/elementos já descritos anteriormente, nesta fase:

1. Adicionamos um objetivo ao jogo. Para obter detalhes sobre o objetivo e como jogar, visite a página "[Como executar e jogar!](https://github.com/iamfurukawa/CG/wiki/Como-executar-e-jogar!)";
2. Uma textura foi aplicada no vulcão. Agora ele parece mais ameaçador (e realmente é!);
3. Foi adicionada uma nova câmera, exibindo a área com o chão texturizado, onde você pode observar o Shrek dançando e o dragão. Para acessá-la, basta apertar '0';
4. Detecção de colisão entre o barco 1 (barco do jogador) e o barco 2 (barco inimigo);
5. O jogo agora possui uma tela inicial que exibe os controles e informações sobre o jogo e o seu objetivo, além de possuir um botão para iniciar o jogo;
6. Agora é possível verificar o tempo restante e a pontuação no novo elemento da User Interface, exibido no canto superior esquerdo da tela;
7. Incluímos músicas no jogo, incluindo música padrão, de vitória, de derrota e a música tocada na nova câmera.
