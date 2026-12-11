# CRITÉRIOS · o que conta como validado

O Claude confere cada post marcado `pronto` contra esta lista. Um post só fica `validado` quando **todos** os itens passam.

## Conteúdo

- [ ] **Fonte checada e citada:** cada número, data, nome e afirmação tem fonte no campo `fonte` do slide e no `roteiro.md`, com link. Fonte é documento oficial, veículo identificado ou fala gravada. Post anônimo ou "dizem que" não conta.
- [ ] **Fonte conferida na origem:** o Claude abriu o link e o dado está lá, com a mesma data e o mesmo número.
- [ ] **Opinião separada de fato:** análise do Ubatuba Reage aparece como "Análise Ubatuba Reage", nunca como fato.
- [ ] **Sem acusação sem prova:** nenhuma pessoa é acusada de crime ou irregularidade sem documento ou decisão que sustente.
- [ ] **Data certa:** o post diz quando o fato aconteceu e não trata notícia velha como nova.

## Imagens

- [ ] **Crédito em toda imagem**, no slide e em `creditos.md` (regra completa em [MUSE.md](MUSE.md)).
- [ ] **Origem permitida:** foto própria, divulgação oficial, Creative Commons com atribuição ou autorização do autor.
- [ ] **Sem bloco cinza:** nenhum slide com `imagem: ""` sobrando, a não ser que o layout seja sem foto.
- [ ] **Imagem combina com o texto** do slide e não engana sobre lugar ou data.

## Template (carrossel 3:4)

- [ ] **Só `CONFIG` e `SLIDES` mudaram** em relação a `templates/template-ubatubareage-1.html`.
- [ ] **Nenhum slide com "TEXTO LONGO DEMAIS"** (borda vermelha).
- [ ] **Limites de palavras:** título até ~14, texto até ~40, ponte até ~7.
- [ ] **7 a 10 slides**, começando com `capa` e terminando com `cta` ou `oferta`.
- [ ] **Identidade visual intacta:** laranja #F0360A, preto #0E0E10, claro #F4F2EE, fontes Anton e Inter Tight, barra superior e logo.

## Tom

- [ ] Direto, local, sem sensacionalismo, sem caixa alta fora dos títulos e sem palavrão.
- [ ] Fala com o morador de Ubatuba ("você", "seu bairro") e explica o que muda na vida dele.
- [ ] Termina com pergunta ou chamada para comentar.

## Story

- [ ] 1 a 3 telas, uma informação por tela, fonte na própria tela.
- [ ] Notícia do dia (trânsito, chuva, aviso, evento hoje). Se pede explicação, vira carrossel.

## Rodadas e estados

| Formato | Máximo de rodadas |
|---|---|
| Carrossel | 3 |
| Story | 1 |

Estados do `STATUS.md`: `rascunho` → `pronto` → `ajustes` → `pronto` … → `validado` → `aprovado` → `publicado`. Se as rodadas acabarem sem validar: `elton-decide`.

## Quando sobe para o Elton

- Quando o post fica `validado`, o Claude avisa o Elton com o nome do post e o caminho de `carrossel.html`.
- Quando as rodadas acabam sem validar (`elton-decide`), o Claude avisa com o item que não passou.
- Só o Elton muda para `aprovado`. Depois de aprovado, a pasta vai para `aprovados/`. O Elton publica e marca `publicado`.
