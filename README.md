# Sites cinematográficos

Uma skill que ensina a IA a criar sites de rolagem com cara de cinema: o mesmo
objeto vai mudando enquanto a pessoa rola a página. Ele se abre em peças, gira,
troca de cor, vai do dia para a noite, e o texto reage junto.

Ela foi feita para o **Google Antigravity** com o **Nano Banana 3**, o modelo de
imagem do Google, mas também funciona no **Claude Code**.

## O que você precisa

- O Google Antigravity instalado (o app ou a linha de comando).
- Uma conta Google com um plano que inclua o gerador de imagens do Antigravity.
- Não precisa de chave de API nem de cartão: as imagens saem do gerador do
  próprio Antigravity, dentro do plano.

**Atenção ao limite:** o gerador de imagens do Antigravity faz poucas imagens
por janela de 5 horas (na prática, umas 8 a 10). Um site completo usa umas 15 a
20. A skill gera da mais importante para a menos importante e para quando a cota
acaba, dizendo o que ficou faltando. Aí é esperar a janela voltar e pedir o resto.

## Como instalar

### No Antigravity

Abra a pasta do seu projeto no Antigravity e mande esta mensagem:

```
Instala a skill do repositório https://github.com/matheusbattisti/sites-cinematograficos nesta pasta, em .agents/skills, e me confirma quando ela aparecer.
```

Se preferir fazer na mão: copie a pasta `sites-cinematograficos` deste
repositório para dentro de `.agents/skills/` no seu projeto.

### No Claude Code

Copie a pasta `sites-cinematograficos` para `.claude/skills/` no seu projeto
(ou para `~/.claude/skills/` para valer em todos os projetos).

## Como usar

São três pedidos, um depois do outro, na mesma conversa.

**1. As imagens.** Diga o que é o objeto e o nome da marca (inventado):

```
Usa a skill sites-cinematograficos para fazer as imagens do site do ORBITA, um relógio de pulso de titânio com o mostrador azul escuro, de uma marca inventada.

Quero a imagem principal, o recorte, o relógio aberto em peças, os oito ângulos e o mostrador em mais duas cores.

Ainda não escreve o código do site.
```

**2. O site.** Quando as imagens estiverem prontas:

```
Agora monta o site com essas imagens, numa pasta chamada site. No fim a pessoa tem que conseguir comprar: escolher a cor, a quantidade e ver o pedido salvo depois de recarregar a página.
```

**3. O acabamento.** Olhe a página rolando e diga o que está estranho, ou peça
para a própria IA conferir:

```
Confere a página rolando do começo ao fim, em tela grande e em tela de notebook, e arruma o que estiver estranho.
```

Já tem as imagens prontas? Pule o primeiro pedido: coloque as imagens numa pasta
`imagens` e peça direto o site, dizendo o que tem em cada imagem.

## O que tem aqui dentro

| Arquivo | Para que serve |
|---|---|
| `sites-cinematograficos/SKILL.md` | A receita principal, que a IA lê primeiro |
| `sites-cinematograficos/references/imagens.md` | Como pedir as imagens para elas saírem iguais entre si |
| `sites-cinematograficos/references/site.md` | Como cada seção da rolagem funciona por dentro |
| `sites-cinematograficos/references/acabamento.md` | O que conferir na página antes de dar por pronta |

## Dicas

- O que faz o site impressionar é o **mesmo objeto** em vários estados. Gaste
  tempo na imagem principal: todas as outras saem dela.
- Marca e produto inventados. Se for o seu produto de verdade, não deixe a IA
  "melhorar" o produto a ponto de ele não ser mais o que você vende.
- Esses sites pesam. Em computador sem placa de vídeo a rolagem pode ficar
  travada; confira num notebook comum antes de publicar.

## Licença

MIT. Use, mude e compartilhe à vontade.
