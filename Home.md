Bem vindo a Wiki do projeto de Computação Gráfica!

O tema do trabalho é de um jogo interativo de carros, em que o usuário pode mover um carro em diferentes direções em uma pista, podendo alternar a câmera entre duas visões.

Controles:
As teclas W e A movimentam o carro na pista.
A tecla Q alterna a câmera.

Na implementação do ThreeJS, cada objeto 3D criado possui uma própria matriz de transformação, e a cena uma matriz própria de visualização também.

Esse projeto da matéria Computação Gráfica é composto pelos integrantes:

    Natham Coracini - R.A. 743582
    Lucas Granja Toniello - R.A. 726560
    Giovanni Alvarenga Silva - R.A. 726525

Foi usado o three.js para auxiliar e facilitar a implementação das atividades.

Para rodar o código é necessário rodar a partir de um servidor HTTP, já que browsers não acessam diretamente arquivos locais. Para tal, pode ser usado um servidor em Node.Js:

npm install http-server -g

E para rodar:

http-server . -p 8000

Basta então, acessar 127.0.0.1:8000 no browser.

