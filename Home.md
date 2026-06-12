# Piscina de Bolinhas Medieval – Sistema de Raycasting na Unity

## integrantes:
   
   - Miguel Fauzi Carvalho Santos 
   -  Lorena Mansi 

## Objetivo 

O objetivo deste projeto é desenvolver um sistema interativo na Unity baseado em Raycasting, criando uma experiência jogável em um ambiente 3D chamado “Piscina de Bolinha Medieval”. A proposta consiste em permitir que o jogador interaja com objetos presentes na cena por meio de diferentes tipos de raycast, cada um com uma funcionalidade específica dentro da gameplay.

Além disso, o projeto busca aplicar conceitos fundamentais de desenvolvimento de jogos, como instanciamento de prefabs, manipulação de objetos em tempo de execução e criação de sistemas de spawn dinâmicos. Dessa forma, o jogador é desafiado a reagir aos alvos que surgem continuamente no cenário, tornando a experiência mais interativa e dinâmica.

O projeto também tem como objetivo reforçar o entendimento sobre lógica de programação aplicada a jogos, interação entre câmera e ambiente 3D, e o uso de ferramentas da Unity para construção de mecânicas simples, porém funcionais.

## Descrição do projeto 

O projeto “Piscina de Bolinha Medieval” foi desenvolvido na Unity com o objetivo de criar uma cena interativa em 3D baseada no uso de Raycasting. A proposta consiste em um ambiente simples onde o jogador assume o papel de um mago medieval em primeira pessoa e, por meio de sua magia telepática, consegue interagir com esferas distribuídas pelo cenário através de diferentes tipos de raycast, cada um com uma função específica dentro da jogabilidade.

Na cena, os objetos-alvo são gerados dinamicamente por um sistema de spawn, criando uma experiência contínua de interação e desafio. O jogador deve utilizar os controles para mirar e interagir com esses alvos, que podem mudar de estado ao serem atingidos.

O projeto busca aplicar conceitos fundamentais de desenvolvimento de jogos, como raycasting, instanciamento de prefabs, manipulação de objetos em tempo de execução e controle de lógica de spawn. Além disso, a cena foi construída de forma simples e funcional, priorizando a jogabilidade e a demonstração clara dos sistemas implementados.

A estética e o tema “medieval” servem como base criativa para a ambientação, enquanto os sistemas técnicos garantem o funcionamento da mecânica principal do jogo.

## Etapas realizadas 

O desenvolvimento do projeto “Piscina de Bolinhas Medieval” passou por diferentes fases, desde a idealização da proposta até a implementação inicial dentro da Unity.

Primeiramente, foi realizada a etapa de concepção da ideia, na qual foi definido o conceito do jogo, ambientado em um cenário medieval interativo com mecânicas baseadas em raycasting, assim como a montagem do cenário onde o jogo ocorre, utilizando os assets que serão apresentados nas referências.

Em seguida, ocorreu a fase de planejamento do projeto, na qual foram definidos os objetivos da gameplay, as interações principais do jogador e os tipos de objetos que fariam parte do cenário, como as esferas interativas.

Depois disso, foi iniciada a etapa de criação do ambiente na Unity, com a construção da cena base, o posicionamento dos objetos e a organização do espaço jogável.

Na sequência, foi desenvolvida a implementação inicial das mecânicas de interação, utilizando raycasting para permitir que o jogador interaja com os objetos do cenário em primeira pessoa. Para isso, foram implementadas três formas diferentes de lançamento do raycast, cada uma responsável por uma interação específica dentro da gameplay.

Por fim, foi realizada a etapa de testes iniciais, com o objetivo de verificar o funcionamento do raycasting, a detecção dos objetos e a resposta das interações dentro da cena.


<img width="1359" height="583" alt="imagemcenario" src="https://github.com/user-attachments/assets/4a99520f-a089-4f69-a24c-57474bdce5fd" />



# Implementação do Raycast (MagicRay)

Após definirmos e organizarmos o cenário, adicionando os componentes de física e os colisores necessários para a interação dos objetos, o próximo passo foi programar o lançamento dos raycasts e definir como eles seriam utilizados dentro da gameplay.

O primeiro raycast implementado no projeto tem a função de destruir as esferas presentes no cenário. Para criar essa mecânica, foi desenvolvido um script chamado "MagicRay", responsável por detectar quando o jogador pressiona o botão esquerdo do mouse.

Quando o clique é realizado, o método Shoot() é executado. Dentro desse método, a função Physics.Raycast() lança um raio invisível a partir da posição do jogador na direção para a qual ele está olhando. Esse raio percorre uma distância máxima previamente definida e verifica se houve colisão com algum objeto do cenário.

Caso o raio atinja um objeto, o sistema registra essa informação e verifica se o objeto possui a tag "Target". A utilização de tags permite identificar quais objetos podem ser afetados pela magia do jogador. Se a condição for atendida, o comando Destroy() é executado, removendo imediatamente o objeto da cena.

É importante ressaltar que o raio é lançado a partir do centro da tela, acompanhando a direção da câmera do jogador. Dessa forma, é necessário mirar corretamente para atingir os alvos desejados. Além disso, este script, assim como os demais responsáveis pelo lançamento dos raycasts, foi aplicado ao objeto Main Camera, permitindo que todas as interações fossem realizadas de acordo com o campo de visão do jogador.

<img width="757" height="567" alt="image" src="https://github.com/user-attachments/assets/1f2e8a51-cd09-42a3-963d-3fb63095851c" />


## PushRay

O segundo raycast implementado no projeto recebeu o nome de "PushRay" e tem a função de empurrar os objetos presentes no cenário. Essa mecânica foi criada para demonstrar uma forma diferente de interação utilizando raycasting, permitindo ao jogador mover as esferas por meio de uma espécie de magia telecinética.

O script é ativado quando o jogador pressiona a tecla E. Nesse momento, o método Shoot() é executado e cria um raio invisível utilizando a função Camera.main.ViewportPointToRay(). Essa função é responsável por gerar um raycast a partir de um ponto específico da tela, utilizando as coordenadas do viewport da câmera. No projeto, foram utilizadas as coordenadas (0.5, 0.5), que representam exatamente o centro da tela. Dessa forma, o raio é lançado sempre na direção da mira do jogador, tornando a interação mais intuitiva e semelhante à encontrada em diversos jogos em primeira pessoa.

Após a criação do raio, a função Physics.Raycast() verifica se algum objeto foi atingido dentro da distância máxima definida. Caso ocorra uma colisão, o sistema procura um componente Rigidbody no objeto atingido. Esse componente é responsável por permitir que o objeto seja afetado pela física da Unity, possibilitando movimentações, colisões e a aplicação de forças.

Se um Rigidbody for encontrado, o comando AddForce() é utilizado para aplicar uma força na mesma direção do raio lançado. A intensidade dessa força é determinada pela variável force, configurada previamente no script. Como resultado, o objeto é impulsionado para frente, criando o efeito visual de uma magia capaz de mover elementos do ambiente sem a necessidade de contato físico direto.

Assim como o primeiro raycast, essa mecânica exige que o jogador mire corretamente em seu alvo, pois apenas os objetos atingidos pelo raio poderão receber a força aplicada. 

obs( no console é possivel ver para onde o raio esta sendo lançado 

<img width="598" height="611" alt="image" src="https://github.com/user-attachments/assets/442f6699-67dd-42f8-aa45-2920dd2dea28" />


## ColorRay

O terceiro raycast implementado no projeto recebeu o nome de "ColorRay" e tem como objetivo alterar a cor das esferas presentes no cenário. Essa mecânica foi desenvolvida para demonstrar outra aplicação do raycasting, permitindo ao jogador modificar visualmente os objetos com os quais interage.

O script é ativado enquanto a tecla Espaço permanece pressionada. Durante esse período, o método Shoot() é executado continuamente, verificando se algum objeto está sendo atingido pelo raycast.

Diferentemente dos raycasts anteriores, este utiliza a função Camera.main.ScreenPointToRay(Input.mousePosition). Esse método cria um raio invisível a partir da posição atual do cursor do mouse na tela. Dessa forma, o jogador não precisa utilizar apenas o centro da visão para interagir, podendo apontar diretamente para os objetos utilizando o cursor.

Após a criação do raio, a função Physics.Raycast() verifica se houve colisão com algum objeto dentro do alcance definido. Caso um objeto seja atingido, o sistema verifica se ele possui a tag "Target", garantindo que apenas os objetos desejados possam sofrer alterações.

Quando a condição é atendida, o script procura o componente Renderer do objeto atingido. Esse componente é responsável pela aparência visual do objeto dentro da cena. Em seguida, o material recebe uma nova cor gerada aleatoriamente através da função Random.value, que produz valores aleatórios para os canais vermelho, verde e azul (RGB).

Durante o desenvolvimento, também foi utilizada a função Debug.DrawRay(), que desenha uma linha vermelha temporária na janela de visualização da Unity. Esse recurso auxiliou na depuração do projeto, permitindo visualizar a direção do raycast e verificar se ele estava sendo lançado corretamente durante os testes.
Como resultado, cada vez que uma esfera é atingida pelo raycast, sua cor é alterada para uma combinação aleatória.

<img width="631" height="396" alt="image" src="https://github.com/user-attachments/assets/d3f1d82a-abc2-4ed1-b800-3eb1bd1a87f5" />
<img width="777" height="419" alt="image" src="https://github.com/user-attachments/assets/ae31909c-d6c8-4a09-9f28-8555e0aaef5c" />


# Configurando o Prefab 

Além das mecânicas de raycasting, o projeto também utiliza o sistema de Prefabs da Unity para gerar automaticamente novas esferas durante a partida.

Um Prefab é um modelo de objeto reutilizável que armazena todas as características de um GameObject, incluindo componentes, materiais, scripts, colisores e configurações. Dessa forma, em vez de criar manualmente cada esfera dentro da cena, foi possível criar um único modelo e utilizá-lo sempre que um novo objeto precisasse ser gerado.

Para implementar essa funcionalidade, foi desenvolvido o script "TargetSpawner". Seu objetivo é criar novas esferas automaticamente em posições aleatórias do cenário durante um determinado período de tempo.

Ao iniciar a cena, o método Start() executa a Coroutine SpawnLoop(). Coroutines são recursos da Unity que permitem executar ações ao longo do tempo sem interromper o funcionamento do jogo.

Dentro da Coroutine, um contador controla o tempo total de geração dos objetos. Enquanto esse tempo não ultrapassar o limite definido na variável spawnDuration, o método SpawnTarget() é chamado periodicamente. Após cada criação, o sistema aguarda o intervalo especificado em spawnInterval antes de gerar uma nova esfera.

O método SpawnTarget() é responsável por definir uma posição aleatória dentro da área de jogo utilizando a função Random.Range(). Em seguida, o comando Instantiate() cria uma nova cópia do Prefab armazenado na variável targetPrefab.

A utilização de Prefabs trouxe diversas vantagens para o projeto, pois permitiu criar múltiplas esferas de forma automática e organizada. Além disso, qualquer alteração realizada no Prefab original pode ser aplicada facilmente a todas as futuras instâncias geradas pelo sistema, tornando o desenvolvimento mais rápido e eficiente.

<img width="560" height="588" alt="image" src="https://github.com/user-attachments/assets/83d3a1e6-7fac-48cd-9052-8f0f8e1ecf5f" />

<img width="623" height="226" alt="image" src="https://github.com/user-attachments/assets/09f68616-db79-407a-ac3f-9bffbc9ce590" />

<img width="473" height="479" alt="image" src="https://github.com/user-attachments/assets/e760d6a3-c69d-4f49-83aa-3a99a041119a" />

# Movimentação do jogador 

Para permitir que o jogador explorasse o cenário e interagisse com os objetos, foi desenvolvido um sistema básico de movimentação utilizando o componente `CharacterController` da Unity.

O script "PlayerMovement" é responsável por capturar os comandos do teclado e transformá-los em movimento dentro do ambiente tridimensional. Inicialmente, no método `Start()`, o sistema utiliza a função `GetComponent<CharacterController>()` para obter uma referência ao componente responsável por controlar a movimentação do personagem.

Durante a execução do jogo, o método `Update()` é chamado continuamente a cada quadro. Nesse método, a função `Input.GetAxis()` é utilizada para capturar os comandos de movimentação do jogador. O eixo "Horizontal" corresponde às teclas A e D, responsáveis pela movimentação lateral, enquanto o eixo "Vertical" corresponde às teclas W e S, utilizadas para avançar e recuar.

Após capturar os valores de entrada, o script cria um vetor de movimentação utilizando as direções `transform.right` e `transform.forward`. Essas direções são baseadas na orientação atual do jogador, permitindo que os movimentos acompanhem a direção para a qual a câmera está apontando.

Em seguida, o método `Move()` do `CharacterController` é utilizado para deslocar o personagem. A velocidade do movimento é controlada pela variável `speed`, enquanto o valor `Time.deltaTime` garante que a movimentação ocorra de forma consistente independentemente da quantidade de quadros por segundo (FPS) do computador.

A utilização do `CharacterController` foi escolhida por oferecer uma maneira simples e eficiente de controlar personagens em jogos de primeira pessoa, facilitando a implementação da movimentação sem a necessidade de utilizar diretamente o sistema de física da Unity. Como resultado, o jogador pode se deslocar livremente pelo cenário medieval para observar e interagir com as esferas utilizando as diferentes mecânicas de raycasting desenvolvidas no projeto.

<img width="608" height="469" alt="image" src="https://github.com/user-attachments/assets/7e8de4e7-8ba8-480a-b5b6-fcc20f4ad10f" />


 # Como se joga 

Ao iniciar o jogo, o jogador assume o papel de um mago medieval em primeira pessoa dentro de uma arena onde esferas mágicas surgem continuamente ao longo da partida. O objetivo é explorar o ambiente e interagir com essas esferas utilizando diferentes tipos de magia baseados em raycasting.

A movimentação é realizada através das teclas W, A, S e D, permitindo que o jogador avance, recue e se mova lateralmente pelo cenário. A direção do personagem acompanha a orientação da câmera, proporcionando uma experiência semelhante à encontrada em jogos de primeira pessoa.

Para interagir com as esferas, o jogador dispõe de três habilidades diferentes:

Botão esquerdo do mouse: lança a magia de destruição (MagicRay), eliminando a esfera atingida.
Tecla E: utiliza a magia telecinética (PushRay), aplicando uma força sobre a esfera e empurrando-a na direção do raio.
Tecla Espaço: ativa a magia de alteração de cores (ColorRay), modificando aleatoriamente a aparência visual da esfera atingida.

As esferas são geradas automaticamente em posições aleatórias da arena através do sistema de Prefabs e Spawn, garantindo que novos alvos estejam constantemente disponíveis para interação.

Para utilizar as habilidades corretamente, o jogador deve mirar nos objetos desejados. Dependendo da mecânica utilizada, o raycast pode ser lançado a partir do centro da tela ou da posição atual do cursor do mouse. Cada habilidade possui uma forma específica de ativação, podendo ser acionada por meio do botão esquerdo do mouse ou por teclas do teclado. Dessa forma, o jogador precisa demonstrar atenção e precisão para atingir os alvos e utilizar suas magias de maneira eficiente.

obs ( lembre-se de focar no centro da tela e usa-lo como referencia para mirar)



# Considerações finais 

Com isso, chegamos ao fim da experiência da Piscina de Bolinhas Medieval. Ao longo do projeto, foi possível explorar diferentes aplicações do raycasting na Unity, utilizando mecânicas de destruição, movimentação e alteração de cores em objetos tridimensionais. Além disso, foram aplicados conceitos importantes como física, colisores, prefabs, geração automática de objetos e movimentação em primeira pessoa.

Esperamos que sua jornada como mago medieval tenha sido divertida e que nenhuma esfera tenha sofrido mais do que o necessário durante os testes. Caso alguma bolinha tenha sido lançada pelos ares, mudado de cor repentinamente ou desaparecido misteriosamente, saiba que isso fazia parte dos experimentos mágicos conduzidos nesta arena.

Obrigado por acompanhar este projeto. Agora guarde sua varinha, descanse seus poderes arcanos e lembre-se: com grandes raycasts vêm grandes responsabilidades.

Fim de jogo.


# Link unity version control

https://cloud.unity.com/home/organizations/4674204493289


# Assets usados 

## https://assetstore.unity.com/packages/2d/textures-materials/brick-textures-lite-free-289917

## https://assetstore.unity.com/packages/3d/props/weapons/low-poly-stylized-medieval-weapon-pack-257450

## https://assetstore.unity.com/packages/2d/textures-materials/wood/hand-painted-seamless-wood-texture-vol-6-162145

# Ferramentas utilizadas 

Unity Engine
## Linguagem C#
## Unity Version Control
## Visual Studio code 
## Asset Store da Unity

