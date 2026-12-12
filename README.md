# Tarkas: estande ao anoitecer

Treino de mira e movimentação em primeira pessoa que roda no navegador. É um galpão estreito e comprido, com pouca luz e grade no chão e nas paredes (no estilo Aim Lab), e alvos de 10 a 110 metros. Você usa um fuzil estilo M4 preto, com silenciador e empunhadura angulada, e escolhe entre mira holográfica ou luneta 1-4x, as duas com retículo limpo (ponto vermelho e cruz fina). Três carregadores de 30 balas aparecem como ícones no canto da tela: cheio, metade ou vazio.

Feito com [Three.js](https://threejs.org/) num único arquivo, `index.html`. Para jogar, basta abrir esse arquivo no navegador.

## Controles

| Tecla | Ação |
|---|---|
| W A S D | andar |
| Shift | correr (segurar) |
| Espaço | pular; levanta se estiver agachado |
| C | agachar (liga e desliga) |
| Z | deitar (liga e desliga) |
| Q / E | lean para a esquerda e a direita (liga e desliga) |
| Botão direito | mirar (liga e desliga) |
| Botão esquerdo | atirar (automático) |
| Rodinha | luneta: para cima 4x, para baixo 1x |
| R | trocar carregador (pega o mais cheio; o que sai volta para o colete) |
| V | checar carregadores |
| H | reabastecer munição |
| Esc | pausa e configurações |

## Etapas

1. **Base** (feita): movimentação estilo Tarkov, lean, fuzil, miras, carregadores, recuo, sons e galpão com alvos.
2. **Mapa:** área pequena e escura com prédio ou bunker.
3. **Bots:** inimigos que se movem e atiram, com sistema de vida.
4. **Multiplayer 1v1:** hospedagem e servidor.
