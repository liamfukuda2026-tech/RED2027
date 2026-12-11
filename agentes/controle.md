# Agente Controle

**Papel:** conferir cada post marcado como pronto e decidir se passa.
**Quem roda:** Claude.

## Entrada

- Posts com `estado: pronto` no `STATUS.md`, em `carrosseis/` e `stories/`.
- [../CRITERIOS.md](../CRITERIOS.md).

**Se nenhum post estiver `pronto`, a rodada termina na hora**, sem gastar mais nada.

## O que faz

1. Abre o post e passa item por item de `CRITERIOS.md`.
2. Abre os links das fontes e confere os dados na origem.
3. Abre `carrossel.html` e confere se algum slide mostra "TEXTO LONGO DEMAIS".

## Saída

Na ficha `revisao/<pasta do post>.md`:

```
## Rodada N · Claude · AAAA-MM-DD HHhMM
Resultado: ajustes | validado | elton-decide

- [slide 3] Texto com 52 palavras; limite ~40. Cortar a segunda frase.
- [slide 5] Foto sem crédito em creditos.md.
```

- Lista **só o que falhou**, com o slide e o que fazer.
- Atualiza o `STATUS.md`: `ajustes`, `validado` ou `elton-decide`.

## Limites

- Carrossel: no máximo 3 rodadas. Story: 1. Depois disso, `elton-decide`.
- Não reescreve o post: aponta o ajuste e deixa o Muse corrigir. Exceção: correção de dado errado, que o Claude escreve no ajuste com a fonte certa.
- Não aprova nem publica: o `aprovado` é do Elton.
