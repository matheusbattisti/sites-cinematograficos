# Etapa 2 · O site

Stack: Next.js (App Router) com Tailwind, GSAP com ScrollTrigger. Registre o
plugin uma vez (`gsap.registerPlugin(ScrollTrigger)`) e crie as animações dentro
de `useGSAP` ou de um `useEffect` com `gsap.context`, limpando ao desmontar.
Componentes com GSAP são `"use client"`.

## Tamanho da rolagem (vale para todas as seções)

Rolagem demais cansa: a pessoa gira a roda e nada acontece. Regra:

- A página inteira tem no máximo umas 10 telas de altura: do topo ao fim, uns 80
  a 100 passos de roda do mouse numa tela de 1600x900.
- Seção presa: end: "+=150%" a "+=200%" (1,5 a 2 telas, uns 15 a 18 passos de
  roda). Nunca passe de "+=250%". Use porcentagem da tela, não pixels fixos.
- A cada passo de roda alguma coisa muda na tela. Nada de trecho em que se rola
  e a imagem fica parada: a pausa no fim de uma animação é de no máximo 10% do
  trecho da seção.
- Se a seção tem muita coisa para mostrar (6 peças, 8 ângulos), acelere a
  animação; não alongue a seção.

## As seções e como cada uma funciona

### 1. Abertura (camadas e o nome atrás do objeto)

- Empilhe as camadas com `position: absolute; inset: 0` e `object-fit: cover`,
  na ordem fundo, nome, objeto (recorte), frente.
- O nome é um texto enorme do site, nunca da imagem. Ele fica entre o fundo e o
  recorte. O objeto pode cobrir só a base das letras: o nome tem que se ler inteiro.
- Na rolagem, cada camada anda numa velocidade (`yPercent` ou `scale` diferentes,
  com `scrub: true`): a da frente mais rápida, o fundo mais devagar. O objeto
  cresce um pouco e o nome sobe mais devagar que ele.

### 2. Desmontagem (vista explodida)

- Seção presa: `pin: true`, `end: "+=200%"` (2 telas de rolagem, no máximo), `scrub: true`.
- Cada peça é uma camada do tamanho do palco, já na posição aberta. No estado
  fechado, desloque cada uma com `yPercent` até encaixar em cima da base
  (meça nas imagens), e aumente o grupo (`scale` 1.4 a 1.5) para o objeto
  aparecer grande. No aberto, todas voltam para `yPercent: 0` e o grupo para ~1.05.
- Uma peça por vez, na ordem de cima para baixo. O rótulo de cada peça (nome e
  um número que faça sentido: peso, tamanho, capacidade) entra com uma linha
  fina até ela SÓ depois que a peça saiu do lugar.
- No fim, um respiro curto com tudo aberto (no máximo 10% do trecho), não uma tela inteira parada.

### 3. Giro

- Seção presa, `scrub: true`, `end: "+=200%"` no máximo: o giro inteiro em umas 2 telas.
- Com 8 ângulos, troque a imagem pelo progresso. Com muitos quadros (24 a 36),
  desenhe num `<canvas>`: ache os dois quadros vizinhos do progresso e desenhe o
  de trás inteiro e o da frente com `globalAlpha` proporcional à distância. Assim
  não pisca nem pula.
- Carregue todas as imagens antes de a seção aparecer (`new Image()` e `decode()`).
- Ao lado, o número do grau grande, mudando junto, e uma legenda curta do que se
  vê naquele lado.
- O objeto grande (60 a 80% da altura da tela), sem quadro em volta, com a borda
  da foto se apagando no fundo da seção (máscara radial ou gradiente).

### 4. Troca de cor ou de hora

- As variações empilhadas, cruzando a opacidade pela rolagem, numa seção presa só, com uns 60% de tela por variação (3 cores cabem em `"+=180%"`).
- A cor de fundo da página e a cor do texto mudam junto (anime variáveis CSS no
  `body` ou no contêiner da seção).
- O nome da cor ou a hora aparece grande ao lado e troca junto.

### 5. Trecho horizontal

- Contêiner preso, e dentro dele uma faixa com N telas de `100vw` cada, movida
  com `x: () => -(faixa.scrollWidth - innerWidth)`, `end: () => "+=" + (faixa.scrollWidth - innerWidth)`,
  `invalidateOnRefresh: true`.
- Cada tela tem exatamente a largura da janela e só uma fica visível por vez. De 3 a 4 telas, não mais.

### 6. A ação no fim

- Compra, reserva ou inscrição que funciona de verdade, com resumo e total
  mudando na hora, número ou código no fim, e tudo guardado no `localStorage`
  (continua lá depois de recarregar).
- Sem pagamento real: escreva na tela que é uma demonstração.

## Desempenho

- Imagens em webp, com `width` e `height` definidos. Pré-carregue as da próxima seção.
- Anime só `transform` e `opacity`. Nada de animar `top`, `left`, `width` ou filtros pesados.
- Teste a rolagem com a roda do mouse, não só arrastando a barra.
- Chame `ScrollTrigger.refresh()` depois que as imagens carregarem.

## Antes de entregar

- `npm run build` sem erro.
- Rolagem medida: altura total da página em telas e passos de roda do topo ao fim (ver o tamanho acima).
- Nenhum erro no console.
- A ação do fim testada até o fim, inclusive depois de recarregar a página.
