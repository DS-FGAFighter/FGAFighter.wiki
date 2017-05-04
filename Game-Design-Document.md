# 1 Visão geral

## 1.1 Conceito

O projeto tem como objetivo o desenvolvimento de um jogo, em caráter de humor, do combate entre personagens icônicos da Universidade de Brasília, Faculdade do Gama (UnB/FGA), utilizando como ferramenta de desenvolvimento a plataforma Unity 3D.

## 1.2 Gênero

FGA fighters é um jogo do gênero de ação/luta.

## 1.3 Público-alvo

O jogo não é recomendado para menores de 12 anos.
Contém violência e presença de armas.

## 1.4 Estilo e aspecto

FGA Fighter é um jogo de luta 2D para dois jogadores que lembra os clássicos jogos de arcade.

# 2 Gameplay e mecânicas

## 2.1 Gameplay

### 2.1.1 Progressão

Ao iniciar o jogo será exibido o menu principal onde os jogadores poderão iniciar uma nova partida sendo levados para a escolha de personagens, após ambos os jogadores confirmarem com quais lutadores eles desejam jogar os jogadores deverão escolher o cenário onde acontecerá a luta, com todas as opções da partida definidas os jogadores deverão utilizar os comandos de seus respectivos personagens para zerar a vida de seu oponente, e consequentemente, garantir a vitória.

### 2.1.2 Estrutura de desafio

O FGA Fighter promove uma competição de habilidade e destreza entre os jogadores que, utilizando os recursos de controle do jogo, como ataque e defesa, tentarão lutar da melhor forma possível com o objetivo de esvaziar a barra de vida uns dos outros.

### 2.1.3 Objetivos

Para se ganhar uma partida do jogo é necessário zerar a vida do oponente.

### 2.1.4 Fluxo

O fluxo de gameplay do jogo se dá através da contínua tentativa de atingir o oponente com golpes, diminuindo assim o número de pontos de vida deste.

## 2.2 Mecânicas

### 2.2.1 Física

Dentro de um jogo que envolve combates corpo-a-corpo, é de suma importância realizar o tratamento de algumas características que dizem respeito a física utilizada pelo jogo.

Sendo assim, trataremos nesta seção os seguintes elementos a serem posteriormente levados em consideração no desenvolvimento:


* Movimentação: O sistema de movimentação deverá permitir que os jogadores se movimentem ao longo do espaço disponível no jogo (cenário).

* Colisões: O tratamento de colisões do jogo deverá impedir que dois jogadores se mantenham na mesma posição ao mesmo tempo.

* Gravidade: A “força gravitacional” presente no jogo deverá fazer com que os jogadores sejam impulsionados em direção ao chão do cenário ao efetuarem ações como saltar.

### 2.2.2 Movimentação

Se tratando de um jogo de combate entre jogadores, a movimentação é parte essencial da mecânica de jogo, desta forma, dentro de um turno os jogadores deverão ser capazes de se movimentar para ambos os lados na horizontal.

Além disso, os jogadores terão a possibilidade de se agachar e, levando em consideração a mecânica de gravidade, os jogadores também deverão ter a opção de realizar “saltos”.

### 2.2.3 Ações

Os jogadores terão como possibilidades de ações dentro de combates:

* Aplicação de golpes para causar dano ao oponente, sendo dois ataques simples e dois ataques especiais para cada personagem;

* Defesa, onde o jogador consegue se esquivar de golpes;

* Pulo, onde o jogador cria uma distância vertical em relação ao chão do cenário;

* Agachamento, onde o jogador consegue diminuir a área ocupada pelo seu personagem dentro do cenário.

### 2.2.4 Combate

Dentro do jogo, o combate se dará através da utilização de golpes, que, ao serem utilizados com o personagem virado para o oponente e há um distância previamente estabelecida, causarão danos, diminuindo assim o número de pontos de vida do oponente.

### 2.2.5 Fluxo de telas

O fluxo de telas deverá iniciar na tela de menu, onde o jogador deverá ter, no mínimo, a seguinte opção:

* Iniciar jogo, que leva o jogador à uma tela de escolha de personagens, para que este possa logo em seguida escolher um cenário através de tela de seleção de cenário, para enfim, chegar à tela de combate. Ou seja, o fluxo de telas para esta opção é: Selecionar personagem > Selecionar Cenário > Combate.

## 2.3 Replay e salvamento

O jogo não apresentará modos de replay e, por se tratar de um jogo de partidas rápidas, onde não há nenhuma evolução em termos de status nos personagens, não apresentará mecanismos de salvamento.

## 2.4 Easter eggs

É tido como objetivo da equipe que haja a colocação no jogo de alguns easter eggs relacionados a cada um dos personagens.

# 3 História e personagens

## 3.1 História e narrativa

A faculdade do Gama oferece diversas disciplinas para os seus alunos, porém, devido ao elevado número de alunos, surge assim uma competição para a conquista da tão sonhada disciplina do semestre através da utilização das mais variadas táticas de combate (referência ao jogo FGA Tactics que está em processo de desenvolvimento na disciplina Técnicas de Programação). Mas após o surgimento de tal competição, cansados de ainda assim não conseguirem suas disciplinas, os estudantes das cinco engenharias da FGA desistiram de usar táticas para conseguir pegar as materiais e resolveram partir para a violência.

## 3.2 Universo do jogo

### 3.2.1 Estilo e aspecto do mundo

O universo do jogo retrata o ambiente universitário e de convívio comum dos alunos da FGA.

### 3.2.2 Áreas

Existem três cenários principais onde ocorrem os eventos do jogo: UAC, sala S9 e MESP.

## 3.3 Personagens

Os personagens do jogo serão figuras representativas das 5 engenharias presentes na FGA: engenharia automotiva, engenharia aeroespacial, engenharia de energia, engenharia de software e engenharia eletrônica.

# 4 Interface

## 4.1 HUD

O HUD do FGA Fighter será composto por duas barras que indicarão os pontos de vida de cada um dos jogadores e, duas barras que indicarão os recursos para utilizar os golpes especiais de cada um dos jogadores.

## 4.2 Controles

As ações dos jogadores dentro de turnos do jogo serão controladas por padrão através de quatro teclas de movimentação e quatro teclas de ataque, sendo duas delas para ataques básicos e duas delas para ataques especiais.

## 4.3 Áudio, música e efeitos sonoros

A trilha sonora do jogo será desenvolvida no estilo 8/16 bits referenciando os antigos jogos de arcade e, os efeitos sonoros serão retirados de sites disponibilizadores de efeitos sonoros gratuitos.

# 5 Informações técnicas

## 5.1 Sistema alvo

Microsoft Windows

## 5.2 Software de desenvolvimento

Os softwares utilizados para o desenvolvimento serão a plataforma Unity 3D e o Photoshop.

# 6 Arte de jogo

A arte conceitual dos personagens do jogo FGA Fighter teve como inspiração elementos reais presentes no cotidiano da Universidade e, através de tais elementos, reproduz de forma caricata os cursos e seus alunos, contextualizando de forma cômica os combates que se sucedem nas partidas do game.

<img src="http://i.imgur.com/W025IAa.jpg" alt="Arte Conceitual de Personagem da Engenharia Eletrônica" width="400px" height="400px"/>

Arte Conceitual de Personagem da Engenharia Eletrônica

<img src="http://i.imgur.com/EBJRzMA.jpg" alt="Arte Conceitual de Personagem da Engenharia de Energia" width="400px" height="400px"/>

Arte Conceitual de Personagem da Engenharia de Energia

<img src="http://i.imgur.com/ldsnFB7.jpg" alt="Arte Conceitual de Personagem da Engenharia de Software" width="400px" height="400px"/>

Arte Conceitual de Personagem da Engenharia de Software

<img src="http://i.imgur.com/kkqvCrp.jpg" alt="Arte Conceitual de Personagem da Engenharia Aeroespacial" width="400px" height="400px"/>

Arte Conceitual de Personagem da Engenharia Aeroespacial

<img src="http://i.imgur.com/L0R0DZag.jpg" alt="Arte Conceitual de Personagem da Engenharia Automotiva" width="400px" height="400px"/>

Arte Conceitual de Personagem da Engenharia Aeroespacial