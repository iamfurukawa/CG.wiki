## Atividade 2 (A2) - Entrega: 09/05
- Visualização de dois objetos diferentes;
- Construção das matrizes na CPU para envio a GPU:
- Transformação do modelo (uma diferente para cada modelo);
- De visualização (uma para toda a a cena).

# Material utilizado!
Foram adicionadas novas bibliotecas:
1. [DDSLoader](https://gist.github.com/brett19/13c83c2e5e38933757c2) Auxiliar para a biblioteca MTLLoader;
2. [JQuery](https://jquery.com/download/) Para facilitar a manipulação da DOM e musica;
3. [MTLLoader](https://threejs.org/docs/#examples/loaders/MTLLoader) Carregar objetos com textura;
4. [Sky](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Sky.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o céu;
5. [Water](https://github.com/mrdoob/three.js/blob/master/examples/js/objects/Water.js) Na verdade é um objeto, mas é de terceiros, para mais informações só acessar o link! Foi usado para representar o mar;
6. E mais objetos, **free's** como o segundo barco, bússola, montanha e o dragão.

# O que foi realizado?

Nesta fase além da adição dos novos objetos foram construídas duas matrizes (uma de escala e outra de translação) para a montanha e outra para o dragão para lugares e escalas diferentes! As matrizes foram construídas com o auxílio da biblioteca THREE.JS, na CPU, e enviadas para a GPU junto com os _shaders_.

# Foi feito algo a mais que o requisitado?

**Sim! :D**
1. Foram adicionados a movimentação do barco principal. Para movimentar use as teclas A/W/S/D;
2. O Norte da bússola é fixa no outro objeto, o barco 2, usamos atan2(x,y) para o cálculo;
3. A câmera e a bússola segue o barco em movimento;
4. Foram adicionados mais objetos além dos 2 requisitados;
5. Foi adicionado o mar;
6. Foi adicionado o céu como Skybox;
7. Foram adicionadas 2 câmeras, uma em terceira pessoa e outra com a visão de cima. Para mudar de câmera aperte 1 ou 2.

# O que não está totalmente funcional?

1. Quando o barco chega perto ou vai muito para os lados, a montanha e o dragão somem! D:
2. O barco não rotaciona quando é movimentado :(
_Isso será corrigido nas próximas fases_