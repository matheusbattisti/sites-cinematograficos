# Etapa 1 · As imagens

Tudo nasce da imagem principal. Se ela estiver boa, o resto do site sai consistente.

## A imagem principal

- 16:9, na maior resolução que o gerador fizer.
- O objeto inteiro, no centro ou um pouco de lado, ocupando bem a imagem.
- Fundo e luz fixos. Para produto: fundo de estúdio liso (cinza claro ou quase
  preto) com luz suave de cima e uma sombra leve. Para lugar ou cena: uma vista
  com frente, meio e fundo bem separados, porque isso vira paralaxe.
- Nada de texto, logo, número ou marca d'água dentro da imagem.
- Salve como `imagens/principal.png` (ou `angulo-000.png` se for produto que vai girar).

## Os estados, derivados dela

Em cada pedido, mande a imagem principal como referência e diga o que NÃO pode
mudar: "mesmo objeto, mesma câmera, mesma luz, mesmo tamanho na tela, mesmo fundo".

| Estado | O que pedir | Arquivos |
|---|---|---|
| Recorte | o objeto da imagem principal com fundo transparente de verdade | `produto-recorte.png` |
| Vista explodida | as peças separadas no ar, uma acima da outra, com espaço entre elas, ocupando bem a imagem; depois cada peça recortada num arquivo do tamanho da imagem inteira, na posição aberta | `explodida.png`, `peca-1-<nome>.png` ... |
| Ângulos | o mesmo objeto girando de 45 em 45 graus, mesma câmera e mesma altura | `angulo-000.png` ... `angulo-315.png` |
| Cores | o mesmo objeto em outras cores, mesma câmera e mesma luz | `cor-<nome>.png` |
| Hora do dia | a mesma cena, mesma câmera e enquadramento, de tarde e de noite | `cena-tarde.png`, `cena-noite.png` |
| Montagem | o objeto se formando em etapas (prato vazio, com o purê, com o peixe, pronto) | `etapa-1.png` ... |
| Camadas | a cena separada em fundo, meio e frente, alinhadas exatamente com ela | `0-fundo.png`, `1-meio.png`, `2-frente.png` |

Escolha só os estados que fazem sentido para o objeto. Um mouse pede explodida,
ângulos e cores; um restaurante pede montagem do prato e hora do dia; um prédio
pede ângulos, a luz acendendo e o dia virando noite.

## Ordem de prioridade (a cota é pequena)

1. Imagem principal.
2. Recorte (ou as camadas da cena).
3. O estado que é o "momento" do site (o objeto abrindo, o prato se montando).
4. Ângulos.
5. Cores ou outras horas do dia.

Se a cota acabar no meio, o site ainda funciona com o que saiu até ali.

## O que sai por código, sem gastar cota

- Recorte com fundo transparente, quando o fundo da imagem é liso: remova o
  fundo por cor com uma margem e suavize a borda (Python com Pillow, ou sharp
  no Node). Confira o recorte em cima de um fundo vermelho para ver sobra.
- Camadas da cena: recorte as regiões da própria imagem principal e preencha o
  buraco de trás com a cor ou a textura vizinha. Monte de novo por cima e
  confira se bate com a original.
- Noite a partir do dia: escurecer e esfriar a cena por filtro e acender as
  janelas por código serve de quebra-galho, mas avise que não é uma imagem gerada.

## Conferência

- Monte uma folha com os ângulos (ou as cores, ou as etapas) lado a lado em
  `imagens/folha-<estado>.png` e olhe. Formato, cor, detalhes e tamanho têm que
  bater. Refaça só o que destoar.
- Peças da explodida: monte todas de volta em cima da explodida e confira o encaixe.
- Converta tudo para webp antes de levar para o site.

## Modelo de pedido (troque só o primeiro parágrafo)

```
Quero fazer o site de um produto e vou começar pelas imagens. O produto é o
<NOME>, <o que é, material, cor, detalhes que importam>. O nome e a marca são
inventados, então não pode aparecer nenhuma marca de verdade em nenhuma imagem.

Todas as imagens vão ter o mesmo fundo e a mesma luz: <fundo e luz>. Nada de
texto, logo ou número dentro das imagens. E o produto tem que ser exatamente o
mesmo em todas.

Comece pela imagem principal, em 16:9, na maior resolução que o gerador fizer.
Ela é a referência para todas as outras.

Depois, sempre a partir dela: <os estados escolhidos, um por parágrafo>.

Gere uma imagem por vez, da mais importante para a menos importante. Monte uma
folha com as variações lado a lado, confira e refaça o que destoar.

Ainda não escreva o código do site. Se o gerador de imagens avisar que a cota
acabou, pare e me diga o que ficou faltando.
```
