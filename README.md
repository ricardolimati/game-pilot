# NEON DRIFT

Arcade 2D retrô-neon de sobrevivência em arena fechada: pilote uma nave triangular, destrua ondas de inimigos geométricos, encadeie combos, desvie com dash e sobreviva o máximo que conseguir.

> **Zero dependências.** Todo o jogo (HTML + CSS + JavaScript) roda em um único arquivo, [`index.html`](index.html), usando apenas Canvas API e Web Audio API. Sem bibliotecas, sem imagens, sem build.

## Como jogar

Abra o `index.html` no navegador (duplo clique) e clique em **JOGAR** — ou pressione `Enter`.

### Controles

| Ação | Teclado / Mouse | Toque (telas pequenas) |
| --- | --- | --- |
| Mover | `W A S D` ou Setas | Joystick virtual (lado esquerdo) |
| Mirar | Mouse | Automático no inimigo mais próximo ao atirar |
| Atirar | Clique esquerdo ou `Espaço` (segurar) | Botão **FOGO** |
| Tiro automático | `F` (liga/desliga) | — |
| Dash (invencível) | `Shift` | Botão **DASH** |
| Pausar | `P` ou `Esc` | — |
| Som ligado/desligado | `M` ou botão ♪ | Botão ♪ |
| Começar / jogar de novo | `Enter` ou `Espaço` | Toque em **JOGAR** |

O dash tem barra de recarga no canto inferior esquerdo: enquanto carrega, desvie só com a aceleração da nave; quando estiver **PRONTO**, atravesse inimigos e projéteis sem tomar dano.

## Inimigos

As ondas crescem em quantidade e velocidade; novos tipos são desbloqueados a partir da onda 2 e 3.

| Inimigo | Forma | Comportamento | Vida | Pontos |
| --- | --- | --- | --- | --- |
| **Perseguidor** | Losango vermelho | Segue o jogador em linha reta, com leve ondulação | 1 | 100 |
| **Atirador** | Quadrado laranja | Mantém ~285px de distância, orbita e dispara projéteis lentos telegrafados (mira tracejada + brilho antes de atirar) | 2 | 150 |
| **Divisor** | Hexágono roxo | Avança devagar; ao morrer se divide em 2 **Minis** | 3 | 200 |
| **Mini Divisor** | Hexágono rosa (filho do Divisor) | Perseguição rápida e errática | 1 | 80 |

Inimigos nascem sempre nas bordas da arena, a pelo menos **280px** do jogador — nunca em cima de você.

## Power-ups

Inimigos destruídos têm chance de deixar um item (Divisores e Atiradores têm chance maior). Eles piscam antes de expirar.

| Power-up | Cor | Efeito |
| --- | --- | --- |
| **Escudo** | Ciano | Anel protetor por 8s: absorve o próximo golpe (e te deixa invencível por ~1s) |
| **Tiro Triplo** | Amarelo | Três projéteis em leque por 8s |
| **EMP** | Verde | Detona na coleta: destrói projéteis próximos, causa 1 de dano e empurra inimigos num raio de 280px |

## Sistemas de pontuação

- **Combo:** abates em sequência dentro de 3s aumentam o multiplicador de **×1 até ×8** (barra amarela sob o contador de onda). Levar dano zera o combo.
- **Bônus de onda:** limpar uma onda inteira paga `250 × onda` pontos.
- **Recorde:** salvo automaticamente no `localStorage` e exibido no HUD e na tela inicial.
- Você tem **3 de energia**. Ao perdê-las, a partida termina na tela de Game Over, com pontuação final, recorde e onda alcançada.

## Visual e áudio (o "juice")

- Fundo `#090b14` com grade neon em movimento (parallax conforme a nave se move), estrelas cintilantes, vinheta e scanlines sutis
- Rastro luminoso e glow com `shadowBlur` balanceado em nave, projéteis e inimigos (foco em manter 60 FPS)
- Explosões de partículas e faíscas, textos flutuantes de pontos, anéis de energia
- **Screen shake** em impactos, dash e explosões; **freeze-frame** de 22–35ms ao levar dano ou destruir inimigos grandes
- Áudio 100% procedural via Web Audio API — tiros, explosões, dash, coleta de power-up, EMP e game over são sintetizados na hora, sem arquivos de som

## Estrutura do código

Tudo em `index.html`, organizado em seções comentadas:

1. **Configuração** — constantes de gameplay, canvas responsivo com `devicePixelRatio`
2. **Áudio** — sintetizador Web Audio (osciladores + ruído filtrado)
3. **Entrada** — teclado, mouse e toque (joystick virtual)
4. **Entidades** — jogador, inimigos, projéteis, partículas, power-ups
5. **Spawn/Ondas** — composição de ondas progressivas com margem de segurança
6. **Colisão/Dano** — colisões circulares, escudo, EMP, game over
7. **Efeitos** — partículas, tremor de câmera, freeze-frame, textos flutuantes
8. **Renderização** — fundo/grade, entidades, trilhas e overlays
9. **HUD/UI** — telas inicial, pausa e game over
10. **Loop Principal** — `requestAnimationFrame` com `deltaTime` limitado (clamp) para física estável em monitores de qualquer taxa

Também há pausa automática ao trocar de aba/minimizar a janela.

## Tecnologias

- HTML5 + CSS3 + JavaScript puro (ES6)
- Canvas 2D API
- Web Audio API
- `localStorage` para o recorde

Nenhum framework, nenhuma fonte externa, nenhuma imagem — basta um navegador moderno.

## Dicas

- Use o **dash através** das balas do Atirador em vez de fugir delas: você fica invencível e ainda encurta a distância.
- Persiga **Divisores** para perto de outros inimigos: os Minis que nascem já entram no seu combo.
- Pegue o **EMP** só quando estiver cercado — ele é a sua saída de emergência.
- Deixe o **tiro automático (`F`)** ligado e concentre-se em mirar com o mouse e desviar.
