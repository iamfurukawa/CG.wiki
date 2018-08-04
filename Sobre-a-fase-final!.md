## Atividade 4 (A4) - Entrega: 08/08
**Requisitos básicos:**
- Contendo pelo menos:
- Dois objetos carregados de arquivos
- Cinco objetos no total
- Dois movimentos distintos
- Uso de pelo menos:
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


# Foi feito algo a mais que o requisitado?
**Sim! :D**

1. Adicionamos um objetivo ao jogo, e vários requisitos extras foram incluídos exatamente por isso. Por isso, para obter detalhes sobre o objetivo e como jogar, visite a página "[Como executar e jogar!](https://github.com/iamfurukawa/CG/wiki/Como-executar-e-jogar!)";
2. Uma textura foi aplicada no vulcão. Agora ele parece mais ameaçador (e realmente é!);
3. Foi adicionada uma nova câmera, exibindo a área com o chão texturizado, onde você pode observar o Shrek dançando e o dragão. Para acessá-la, basta apertar '0';
4. Detecção de colisão entre o barco 1 (barco do jogador) e o barco 2 (barco inimigo);
5. O jogo agora possui uma tela inicial que exibe os controles e informações sobre o jogo e o seu objetivo, além de possuir um botão para iniciar o jogo;
6. Agora é possível verificar o tempo restante e a pontuação no novo elemento da User Interface, exibido no canto superior esquerdo da tela;
7. Incluímos músicas no jogo, incluindo música padrão, de vitória, de derrota e a música tocada na nova câmera.
