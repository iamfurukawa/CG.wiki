## Atividade 3 (A3) - Entrega: 18/07
- Visualização de pelo menos quatro objetos diferentes;
- Câmera em pelo menos duas posições diferentes (pode ser alternada por uma tecla ou mouse);
- Implementação de uma curva na cena: movimento ou objeto;
- Shader próprio incluindo o modelo de iluminação e tonalização phong.

# Material utilizado!
**Não foram adicionadas novas bibliotecas!**

Bibliotecas:
1. [DDSLoader](https://gist.github.com/brett19/13c83c2e5e38933757c2) Auxiliar para a biblioteca MTLLoader;
2. [JQuery](https://jquery.com/download/) Para facilitar a manipulação da DOM e musica;
3. [MTLLoader](https://threejs.org/docs/#examples/loaders/MTLLoader) Carregar objetos com textura;
4. [Sky](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Sky.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o céu;
5. [Water](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Water.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o mar;
6. E mais objetos, **free's** como o segundo barco, bússola, montanha e o dragão.

# O que foi realizado?

Nesta fase foram apenas adicionadas o phong e 6 curvas de bezier, já que na fase passada foram adicionados a segunda camera e mais objetos que o necessário.

Como mencionado na fase anterior, as duas diferentes câmeras podem ser acessadas apertando '1' ou '2' no teclado, sendo que '1' acessa a câmera com visão em terceira pessoa e '2' acessa a câmera com visão de cima.

Os quatro objetos presentes na cena no momento são: uma montanha, um dragão, e dois barcos, sendo que um deles é controlado diretamente pelo jogador e o outro se movimenta a partir de movimentos descritos no código (6 curvas de bezier).

O objeto escolhido para aplicar o shader phong foi a montanha. Até o momento, não há nenhuma textura aplicada na montanha.

O objeto escolhido para realizar as 6 curvas de bezier definidas foi o segundo barco.

# Foi feito algo a mais que o requisitado?

**Não! :(**

# O que não está totalmente funcional?

1. Quando o barco chega perto ou vai muito para os lados o dragão some! D:
2. O barco não rotaciona quando é movimentado :(

_Isso será corrigido nas próximas fases_