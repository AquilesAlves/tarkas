# Tarkas Gunfight

Treino de mira e movimentação em primeira pessoa que roda no navegador. Tem dois mapas, e só o escolhido é desenhado. O estande de treino é um galpão estreito e comprido, com pouca luz e grade no chão e nas paredes (no estilo Aim Lab), e alvos de 10 a 110 metros. Você usa um fuzil estilo M4 com lanterna e silenciador removível, e mãos e braços aparecem segurando a arma. Cada parte da arma tem o seu material (alumínio anodizado, aço, polímero e borracha), as quinas pegam luz como peça usinada. O receptor tem silhueta de verdade (boca do carregador alargada, guarda-mato curvo, parte de cima afinando até o trilho), a coronha tem formato de losango como as de polímero de verdade (bloco de cima com painel texturizado, aba com recorte triangular na frente, perna inclinada, base quase reta e soleira de borracha), tudo arredondado e, vista de trás, em losango torto (a linha mais larga fica na altura do meio do painel; fecha rápido em cima e afina devagar até o pé); ela sai direto do fim do receptor, sem tubo nem porca aparecendo; a coronha é compacta (menor que o guarda-mão), e a empunhadura de trás é simples, um retângulo inclinado com as pontas arredondadas, e o carregador de polímero tem as nervuras da grade em 3D; os detalhes pequenos (escamas, pontos, pinos) são desenhados, sem pesar. No gráfico alto o mapa tem o mesmo visual limpo do leve, com grade de 1 m, mais luz e sombras. O menu tem o botão Começar e as estatísticas à esquerda e as opções em abas (Online, Treino, Arma, Imagem e mouse, Controles). Nas configurações você escolhe:

- o mapa: estande de treino, ou **X1**, um galpão de 24 x 44 m com caixas de 1 m e 2 m em combinações espelhadas (pilhas, degraus, uma torre de 3 m), saídas A e B e alvos parados do lado de lá;
- a arma: **M4A1** (padrão, 30 tiros e cadência alta), **AK-47** (madeira, carregador curvo de aço e um trilho sobre a tampa para as miras; bate mais forte, cadência menor e mais coice), **UMP-45** (caixa de polímero, coronha esqueleto, 25 tiros, pouco coice) ou **SPAS-12** (telha da frente comprida com janelas e frisos inclinados, cano exposto com anel na boca, tubo de 8 cartuchos e coronha dobrável com gancho; 8 bagos por tiro, um tiro por clique, dano cai com a distância). Todas aceitam as três miras, o silenciador e a pintura; a empunhadura frontal é só da M4A1 (nas outras a mão vai direto no guarda-mão). A SPAS-12 recarrega um cartucho por vez (o cartucho aparece na mão a cada vez que ela sobe) e atirar interrompe a recarga;
- a mira: holográfica (círculo com quatro traços e ponto no meio), red dot pequena de janela larga com os cantos de cima chanfrados, ou luneta 1-4x com retícula fina. Na luneta em 1x a lente é vazada e mostra a própria imagem da tela (fica idêntica à visão de fora e o mapa é desenhado uma vez só); em 4x uma segunda câmera mostra a imagem ampliada dentro da ocular, com o serrilhado suavizado também lá dentro. Ao mirar, as três miras dão o mesmo zoom de tela;
- a empunhadura frontal: curva num suporte angulado, ou angulada simples;
- a pintura: preta, areia, verde oliva ou uma das estampadas (digital urbano, listras de tigre, floresta, ártico, fibra de carbono, neon, ouro e aço damasco), desenhadas numa textura que se repete sem emenda, sem peso a mais;
- a ponta do cano: com silenciador, ou sem (tiro bem mais alto e com clarão);
- os alvos: caem ao abater, ou ficam em pé e todos andando, para treinar tracking;
- a munição: normal, infinita ou sem recarga;
- o rastro das balas;
- o limite de FPS (30, 60, 90, 144 ou sem limite; padrão 60). Com o menu aberto o jogo desenha só uns 12 quadros por segundo, para não gastar processador à toa;
- a qualidade: **leve**, feita para rodar rápido até em PC fraco, ou **bonita**, com texturas, sombras e reflexos. Dá para escolher a resolução (Auto, 100%, 85%, 70% ou 50%) e o nível de suavização do serrilhado (desligado, normal, alto ou máximo). Em Auto, no modo leve, a resolução baixa sozinha se o FPS cair; e, se o navegador estiver sem aceleração de vídeo, o menu avisa como ligar.

Três carregadores aparecem como ícones no canto da tela: cheio, metade ou vazio (na SPAS-12, os cartuchos do tubo e a reserva). O som é gerado na hora, com eco do galpão (o tiro fica equilibrado com os passos; a página sons.html serve para ouvir e escolher variações de cada som). O tiro é um disparo real de fuzil gravado (da freesound_community no Pixabay, de uso livre); o jogo começa sem silenciador, e com silenciador sai o mesmo tiro, só mais baixo. Os tiros do rival usam o mesmo som, chegando de longe, e o barulho do acerto no aço muda com a distância. Cada tiro tem clarão no cano, um fiapo de fumaça e efeito de impacto (fagulhas e poeira) onde a bala acerta; a arma treme para os lados e vai e volta a cada disparo.

No chão há linha de tiro, divisórias das raias, marcas de distância e sombras macias. As caixas de madeira são cubos de 1 m (dá para subir pulando) e de 2 m (só subindo de uma de 1 m). O personagem tem 1,80 m. Os alvos são de papelão com zonas de pontuação e guardam os furos até levantar de novo. Placas de aço penduradas fazem "ting" e balançam.

Movimentação estilo Tarkov: arranque rápido e parada na hora. A arma faz um "8" a cada passo, a câmera inclina de leve andando de lado, o pulo sobe uns 80 cm, e a aterrissagem dá um tranco. O recuo diminui agachado e mais ainda deitado; o lean funciona em pé, agachado e deitado. Deitar correndo faz o personagem se jogar no chão. Há também uma faca karambit: corta com o botão esquerdo (alternando o lado), dá estocada com o direito e gira na argola ao inspecionar. Com ela na mão a velocidade é a mesma. O jogo não entra em tela cheia sozinho: quem quiser aperta F11.

## Online: X1 contra um amigo

Abra o jogo em **https://aquilesalves.github.io/tarkas/** (dentro do Claude a página bloqueia conexões). No quadro **Online**, um jogador clica em **Criar sala** e recebe um código de 5 letras; o outro digita o código e clica em **Entrar na sala**. Os dois jogos se ligam direto um no outro (WebRTC, pela biblioteca [PeerJS](https://peerjs.com/)); o servidor público e gratuito do PeerJS só apresenta um navegador ao outro.

- O mapa é o X1: quem cria nasce no lado A, quem entra no B.
- Cada um põe o seu nome no quadro Online. O nome do rival aparece em vermelho em cima da cabeça dele (só quando dá para ver ele, não através das paredes), no placar e no aviso de abates no canto de cima à direita (quem matou quem, com fuzil ou faca, e se foi na cabeça).
- Dois modos, escolhidos por quem cria a sala: **Rodadas** (matou ou morreu, depois de 3 segundos os dois voltam ao ponto inicial com vida e munição cheias) e **Livre** (só quem morreu volta).
- O rival aparece como um boneco de roupa escura completa (jaqueta, calça, joelheiras e botas) que anda, corre, agacha, deita, faz lean e mira para onde está olhando, com arma ou faca na mão. Dá para ouvir os passos e os tiros dele, mais baixos de longe.
- Vida 100: tiro na cabeça mata; no corpo e na perna a M4A1 tira 34 e 22, a AK-47 40 e 26, a UMP-45 27 e 18. A SPAS-12 tira por bago 15 no corpo, 30 na cabeça e 10 na perna, caindo com a distância (de perto, um tiro cheio mata). Faca: corte 55, estocada ou cabeça 100.
- O placar, a rodada e o ping aparecem no alto da tela, a vida no canto de baixo.
- As balas atravessam as caixas de madeira, perdendo metade do dano em cada uma (no máximo duas); paredes e concreto seguram o tiro.
- Quem atira confere o acerto no próprio jogo e avisa o outro (como no CS: vale o que o atirador viu).
- Em redes muito fechadas (algumas de empresa ou 4G) a ligação direta pode não abrir; o PeerJS tenta passar pelos servidores de repasse dele, mas pode falhar.

Feito com [Three.js](https://threejs.org/) num único arquivo, `index.html`. Para jogar, basta abrir esse arquivo no navegador.

## Controles

Estas são as teclas padrão. Na pausa (Esc), no quadro **Controles**, você troca qualquer tecla e escolhe, para cada ação, se ela funciona segurando ou alternando (liga e desliga). A corrida também tem essa opção.

| Tecla | Ação |
|---|---|
| W A S D | andar |
| Shift | correr (segurar) |
| Espaço | pular; levanta se estiver agachado |
| C | agachar (liga e desliga) |
| Z | deitar (liga e desliga); há a opção de deitar com dois toques rápidos no agachar |
| Q / E | lean para a esquerda e a direita (liga e desliga) |
| Botão direito | mirar (liga e desliga); com a faca, estocada |
| Botão esquerdo | atirar (automático); com a faca, cortar |
| Rodinha para baixo | luneta: alterna entre 1x e 4x (a rodinha pode ser usada em qualquer ação) |
| R | trocar carregador (pega o mais cheio; o que sai volta para o colete) |
| V | checar carregadores |
| 1 | trocar entre a arma e a faca |
| L | inspecionar a arma ou a faca |
| H | reabastecer munição |
| Esc | abre e fecha a pausa (se o navegador recusar prender o mouse, qualquer tecla ou clique volta ao jogo) |

## Etapas

1. **Base** (feita): movimentação estilo Tarkov, lean, fuzil, miras, carregadores, recuo, sons e galpão com alvos.
2. **Mapa X1** (feito): galpão com caixas de 1 m e 2 m, lados A e B.
3. **Bots:** inimigos que se movem e atiram, com sistema de vida.
4. **Multiplayer 1v1** (feito): conexão direta entre os dois navegadores (WebRTC/PeerJS) com código de sala.
