# Tarkas Gunfight

Treino de mira e movimentação em primeira pessoa que roda no navegador. É um galpão estreito e comprido, com pouca luz e grade no chão e nas paredes (no estilo Aim Lab), e alvos de 10 a 110 metros. Você usa um fuzil estilo M4 com lanterna e silenciador removível, e mãos e braços aparecem segurando a arma. Nas configurações você escolhe:

- a mira: holográfica, red dot pequena ou luneta 1-4x. A luneta mostra a imagem ampliada dentro da ocular, com a arma à vista em volta;
- a empunhadura frontal: curva num suporte angulado, ou angulada simples;
- a cor: preta, areia ou verde oliva;
- a ponta do cano: com silenciador, ou sem (tiro bem mais alto e com clarão);
- os alvos: caem ao abater, ou ficam em pé e todos andando, para treinar tracking;
- a munição: normal, infinita ou sem recarga;
- o rastro das balas;
- a qualidade: **leve**, feita para rodar rápido até em PC fraco, ou **bonita**, com texturas, sombras e reflexos. Dá para escolher a resolução (Auto, 100%, 85%, 70% ou 50%) e o nível de suavização do serrilhado (desligado, normal, alto ou máximo). Em Auto, no modo leve, a resolução baixa sozinha se o FPS cair; e, se o navegador estiver sem aceleração de vídeo, o menu avisa como ligar.

Três carregadores de 30 balas aparecem como ícones no canto da tela: cheio, metade ou vazio. O som é gerado na hora, com eco do galpão, e o barulho do acerto no aço muda com a distância. Cada tiro tem clarão no cano, um fiapo de fumaça e efeito de impacto (fagulhas e poeira) onde a bala acerta; a arma treme para os lados e vai e volta a cada disparo.

No chão há linha de tiro, divisórias das raias, marcas de distância e sombras macias. Caixas de madeira dão para subir pulando (as baixas). Os alvos são de papelão com zonas de pontuação e guardam os furos até levantar de novo. Placas de aço penduradas fazem "ting" e balançam.

Movimentação com peso: o personagem leva um instante para ganhar e perder velocidade. A arma faz um "8" a cada passo, a câmera inclina de leve andando de lado, o pulo é baixo e comprido, e a aterrissagem dá um tranco. Deitar correndo faz o personagem se jogar no chão. Em tela cheia (Chrome e Edge) o Esc abre e fecha a pausa direto.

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
| Botão direito | mirar (liga e desliga) |
| Botão esquerdo | atirar (automático) |
| Rodinha para baixo | luneta: alterna entre 1x e 4x (a rodinha pode ser usada em qualquer ação) |
| R | trocar carregador (pega o mais cheio; o que sai volta para o colete) |
| V | checar carregadores |
| L | inspecionar a arma |
| H | reabastecer munição |
| Esc | abre e fecha a pausa (se o navegador recusar prender o mouse, qualquer tecla ou clique volta ao jogo) |

## Etapas

1. **Base** (feita): movimentação estilo Tarkov, lean, fuzil, miras, carregadores, recuo, sons e galpão com alvos.
2. **Mapa:** área pequena e escura com prédio ou bunker.
3. **Bots:** inimigos que se movem e atiram, com sistema de vida.
4. **Multiplayer 1v1:** hospedagem e servidor.
