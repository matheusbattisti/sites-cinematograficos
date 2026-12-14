---
name: sites-cinematograficos
description: >-
  Cria sites de rolagem cinematográfica, em que o mesmo objeto passa por vários
  estados enquanto a pessoa rola (abre em peças, gira, troca de cor, vai do dia
  para a noite), a partir de imagens geradas com o Nano Banana 3. Use quando a
  pessoa pedir um site de lançamento, de produto, de restaurante ou de qualquer
  negócio "com cara de cinema", com camadas, profundidade, paralaxe, vista
  explodida, giro 360 ou rolagem que conta uma história. Também serve quando a
  pessoa já tem as imagens prontas e quer só o site.
---

# Sites cinematográficos

O que faz um site desses impressionar não é a animação em si: é o MESMO objeto
aparecer em vários estados, sempre igual, e o texto reagir junto com a rolagem.
Por isso o trabalho tem três etapas, nesta ordem, e cada uma é um pedido
separado. Não pule para o código antes de ter as imagens.

1. Imagens: uma imagem principal e todas as outras derivadas dela.
2. Site: uma seção para cada estado.
3. Acabamento: olhar a página rolando e corrigir o que aparece.

Antes de começar, pergunte só o que faltar destas três coisas, numa mensagem:
o que é o objeto (produto, prédio, prato, veículo), o nome da marca (inventado,
nunca uma marca de verdade) e o que o site precisa fazer no fim (comprar,
reservar, entrar numa lista). Se a pessoa já mandou imagens prontas, vá direto
para a etapa 2 e trabalhe com o que existe.

## Etapa 1 · Imagens

Leia `references/imagens.md` antes de gerar. O resumo:

- Primeiro a imagem principal, em 16:9, na maior resolução que o gerador fizer:
  o objeto inteiro, fundo e luz fixos, sem texto, logo ou número dentro. Ela é
  a referência de todas as outras: passe-a junto em cada pedido seguinte.
- Depois, a partir dela, os estados. Escolha os que combinam com o objeto:
  - recorte do objeto com fundo transparente (para o nome ficar atrás dele);
  - vista explodida, com cada peça recortada numa camada do tamanho da imagem
    inteira, já na posição aberta (assim as peças se encaixam de volta);
  - ângulos de 45 em 45 graus com a mesma câmera, a mesma altura e o mesmo
    tamanho na tela;
  - outras cores do mesmo objeto, ou a mesma cena em outra hora do dia;
  - camadas da cena (fundo, meio, frente) para a paralaxe da abertura.
- No fim, monte uma folha com os ângulos ou as variações lado a lado, confira
  se é o mesmo objeto em todas e refaça só o que destoar. Diga quais refez.

**Cota do gerador.** O gerador de imagens do Antigravity entrega poucas imagens
por janela de 5 horas (na prática, umas 8 a 10). Gere uma imagem por vez, da
mais importante para a menos importante, e nunca repita uma imagem sem motivo.
Se o gerador avisar que a cota acabou, PARE e liste o que ficou faltando. Não
troque para outro gerador nem para uma chave de API paga sem a pessoa mandar.
Camadas e recortes podem sair por código, a partir de uma imagem que já existe,
sem gastar cota (veja `references/imagens.md`).

## Etapa 2 · Site

Leia `references/site.md` antes de escrever código. O resumo:

- Next.js com Tailwind, GSAP com ScrollTrigger para a rolagem. 3D com React
  Three Fiber só quando a pessoa pedir ou quando não houver imagem do estado.
- Uma seção por estado, na ordem que conta a história:
  1. abertura: o objeto grande, o nome enorme ATRÁS dele usando o recorte, e as
     camadas andando em velocidades diferentes;
  2. desmontagem: seção presa na tela, o objeto começa fechado e se abre peça
     por peça, com rótulo e número entrando quando cada peça chega no lugar;
  3. giro: seção presa, o objeto gira com a rolagem e o número do grau muda junto;
  4. troca de estado: outra cor ou outra hora do dia, com o fundo e o texto da
     página mudando junto;
  5. um trecho na horizontal, com uma informação grande por tela;
  6. no fim, uma ação que funciona de verdade (compra, reserva, inscrição),
     guardada no navegador, sem pagamento real.
- Só entra a seção que tem imagem para ela. Sem ângulos, não tem giro; sem
  explodida, não tem desmontagem. Nunca finja um estado com imagem esticada.
- Imagens em webp, carregadas antes de a seção aparecer. Tudo com `scrub`, para
  voltar quando a pessoa rola para cima.
- Rolagem curta: cada seção presa com no máximo 2 telas de rolagem e a página
  inteira com umas 10 telas. A cada passo de roda alguma coisa muda; nada de
  trecho em que se rola e a tela fica parada.
- No fim, rode `npm run build` e só diga que terminou se passou sem erro.

## Etapa 3 · Acabamento

Leia `references/acabamento.md`. Abra a página, role do começo ao fim em
1600x900 e em 1280x720, tire prints em vários pontos da rolagem e corrija o que
aparecer. Os defeitos que mais acontecem:

- o objeto cobrindo letras inteiras do nome (pode cobrir só a base delas);
- o objeto pequeno no meio de muito espaço vazio na desmontagem ou no giro;
- borda do retângulo da foto aparecendo sobre o fundo da página;
- texto de uma tela aparecendo por cima da outra no trecho horizontal;
- área em branco grande entre duas seções;
- rolagem longa demais (mais de umas 10 telas, seção presa passando de 2 telas, trecho em que se rola e nada muda);
- texto escuro em cima de fundo escuro.

Diga à pessoa o que corrigiu e o que ficou de fora, com a razão.

## Regras que valem sempre

- Marca, pessoas e lugares inventados. Nada de marca, logo ou personagem real.
- Ícones em SVG feitos no código, sem emoji e sem biblioteca de ícone.
- Nada de texto dentro das imagens geradas: todo texto é do site.
- Não diga que está pronto sem ter rolado a página inteira e rodado o build.
