# Etapa 3 · Acabamento

Site de rolagem só se avalia rolando. Antes de mexer em qualquer coisa, veja.

## Como olhar

1. Suba o site (`npm run build` e `npm start`, ou `npm run dev`).
2. Abra num navegador controlado (o navegador do agente ou Playwright) em
   1600x900 e depois em 1280x720.
3. Role do começo ao fim em uns 40 passos iguais e tire um print em cada passo.
   Monte uma folha com os prints em ordem para enxergar a página inteira de uma vez.
4. Abra o console e anote qualquer erro.
5. Meça a rolagem: a altura da página em telas (scrollHeight / innerHeight) e
   quantos passos de roda de 100 px vão do topo ao fim. Mais de 10 telas ou de
   100 passos é rolagem demais. Role de 100 em 100 px comparando um print com o
   anterior: três ou mais passos seguidos sem mudar nada é um trecho morto.

## O que procurar em cada print

- **Nome:** dá para ler o nome inteiro na abertura? O objeto cobre no máximo a base das letras.
- **Tamanho:** o objeto ocupa bem a tela na desmontagem e no giro, ou está pequeno no meio de um vazio?
- **Bordas:** aparece o retângulo da foto sobre o fundo da página?
- **Sobreposição:** algum texto por cima de outro, principalmente no trecho horizontal?
- **Vazios:** alguma área em branco grande entre seções?
- **Leitura:** texto escuro em fundo escuro, ou claro em claro?
- **Ordem:** os rótulos da desmontagem aparecem antes da peça se mexer? (Não podem.)
- **Saltos:** de um print para o outro, algo pula de lugar ou pisca?
- **Rolagem:** a página passa de umas 10 telas? Alguma seção presa passa de 2 telas, ou tem trecho em que se rola e nada muda? Encurte a seção (end menor) em vez de acrescentar enfeite.

## Como pedir a correção

Descreva o que viu, com números quando der, e o resultado que quer. Um defeito
por parágrafo. No fim, diga o que não pode mudar: "Não mexa na compra, nas
imagens, nos textos nem na ordem das seções. Não gere imagem nova." E peça o
`npm run build` de novo.

Exemplo:

```
Conferi a página rolando e tem quatro coisas para arrumar.

Primeiro, a abertura. O produto está cobrindo o pé do L e boa parte do M, e o
nome perde força. Suba o nome ou desça o produto, para que ele cubra no máximo
um pedacinho da parte de baixo das letras.

Segundo, o giro. O produto está dentro de um quadro pequeno. Tire o quadro e
deixe o produto ocupando mais da metade da largura da tela.

Terceiro, logo depois da ficha técnica aparece uma área em branco grande antes
da compra. Tire esse espaço vazio.

Quarto, a rolagem está longa demais: a página tem 22 telas e a desmontagem
fica presa por mais de 4 telas, com um trecho em que se rola e nada acontece.
Deixe cada seção presa com no máximo 2 telas de rolagem e a página inteira com
umas 10 telas.

Não mexa na compra, nas imagens, nos textos nem na ordem das seções. Não gere
imagem nova. No fim, rode npm run build e confirme que passou sem erro.
```
