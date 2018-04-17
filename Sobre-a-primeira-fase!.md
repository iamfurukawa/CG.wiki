# Sobre a primeira fase!

## Atividade 1 (A1) - Entrega: 18/04
- Visualização de um modelo mais complexo, contendo um número maior de vértices e faces, fornecidos por um arquivo (por exemplo, obj); Alguns repositórios: https://free3d.com, https://nasa3d.arc.nasa.gov/models, https://archive3d.net/, https://www.cgtrader.com, https://www.turbosquid.com
- Utilização simples de shaders, apenas redimensionamento para o volume de visão (código definido por você!); Sem posicionamento correto, textura, iluminação, animação, etc ...

# Material utilizado!

1. Biblioteca [three.js](https://threejs.org) para facilitar o uso de WebGL; 
2. Para o carregamento dos arquivos .obj optamos por utilizar a biblioteca [OBJLoader.js](https://threejs.org/docs/#examples/loaders/OBJLoader);
3. E os arquivos .obj são free.

# O que foi realizado?

Por se tratar de WebGL foi necessária criar uma página padrão importando os scripts .js. Após a criação da estrutura padrão do HTML, foram criados 2 scripts para a criação dos "shaders" que serão usados. Em sequência criamos alguns objetos como a cena, camera, luz. Depois de configurar cada componente associamos o material com os "shaders" criados anteriormente. 

Agora carregamos o .obj com o OBJLoader passando como parâmetro o path do .obj e uma função para aplicar o material que foi criado ou pré definido. Nessa parte foi também realizada o redimensionamento da escala e a sua posição na cena e por fim foi o objeto foi inserido na cena.

Por fim, depois de carregar e redimensionar os objetos, só falta renderizar usando a função do three.js e criando uma função que a cada frame ele vai renderizar a imagem rotacionando o objeto carregado no eixo y.