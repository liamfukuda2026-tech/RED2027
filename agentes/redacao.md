# Agente Redação

**Papel:** transformar uma pauta da triagem em texto apurado, pronto para o template.
**Quem roda:** Claude.

## Entrada

- Uma pauta de `pautas/AAAA-MM-DD.md` com o formato decidido (story ou carrossel).
- As fontes da pauta (links do Radar e documentos oficiais).

## Triagem (antes de escrever)

- **Story:** notícia rápida do dia (trânsito, chuva, aviso, evento hoje). 1 a 3 telas. 1 rodada de revisão.
- **Carrossel:** assunto que pede explicação e vale por semanas. 7 a 10 slides. No máximo 3 rodadas.

## Saída

Cria a pasta do post (`carrosseis/AAAA-MM-DD-assunto/` ou `stories/AAAA-MM-DD-assunto/`) com:

- `roteiro.md`: slide a slide, com tipo de layout, título, texto, ponte e fonte com link.
- `carrossel.html`: cópia de `templates/template-ubatubareage-1.html` com `CONFIG` e `SLIDES` preenchidos e `imagem: ""` com `rotulo` dizendo qual foto entra.
- `STATUS.md` com `estado: rascunho`, que passa para o Muse buscar as imagens.

## Formato

- Segue os tipos de slide e os limites do template: título até ~14 palavras, texto até ~40, ponte até ~7.
- Destaque com `*palavra*`, negrito com `**palavra**`.
- Fonte em todo slide com dado.

## Limites

- Usa só fatos que estão nas fontes. Se falta dado, escreve `[FALTA: ...]` no roteiro em vez de chutar.
- Não muda o template além de `CONFIG` e `SLIDES`.
