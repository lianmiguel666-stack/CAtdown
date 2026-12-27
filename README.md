# CatDown

Um jogo de tiro em primeira pessoa no estilo dos clássicos dos anos 90, só que a sua arma é um **gato laranja** que cospe bolas de pelo. Limpe a arena, quebre a barreira de caixas e entre no portal para ir ao próximo nível. Cada nível fica maior e mais difícil.

Roda direto no navegador, em um único arquivo, sem instalar nada e sem internet.

## Como jogar

Baixe o **`index.html`** e dê dois cliques. Ou ative o GitHub Pages neste repositório (Settings → Pages → branch `main`) para jogar por um link.

**Computador:** `W A S D` anda, o **mouse** mira, **segure o botão esquerdo** (ou `Espaço`) para atirar. Setas também giram. `M` liga/desliga o mini-mapa, `Esc` pausa.

**Celular/tablet:** deite o aparelho. Joystick à esquerda anda, arrastar o lado direito da tela mira, segure **MIAU!** para atirar.

## Regras

- **Peixe** = munição, **sachê** = vida (não volta sozinha). Sem peixe o gato ainda cospe, só que fraco e devagar.
- Inimigos: *Rato Mutante* (rápido), *Aspirador Raivoso* (nível 2+, aguenta muito), *Pepino Atirador* (nível 3+, cospe sementes que dá para desviar) e o chefe *ASPIRADOR SUPREMO* a cada 5 níveis.
- Para passar: mate todos os inimigos (o portal fica verde), **atire nas caixas** que tampam a saída e entre no portal.
- A cada nível a arena cresce, aparecem mais inimigos e pilares, eles ficam mais fortes e rápidos, as caixas ficam mais duras e aparecem menos sachês.
- O recorde fica salvo no navegador.

## Como personalizar

Abra o `index.html` num editor de texto. Logo no começo tem o bloco `window.GATO_CONFIG` com todos os números do jogo comentados em português: dano e cadência do gato, vida e velocidade, tamanho das arenas, quantidade de inimigos, chefe, cores e volume.

## Por dentro

Motor "raycaster" escrito do zero em JavaScript com canvas. Texturas, inimigos, o gato e os sons são gerados por código, sem nenhuma imagem ou som copiado de outro jogo.

## Créditos

Criado por **Lian Evangelista**, com a ajuda do [Claude](https://claude.com), a IA da Anthropic, na verificação de bugs e nos testes.
