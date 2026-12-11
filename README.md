# RED2027 · Redação do Ubatuba Reage

Repositório: `liamfukuda2026-tech/RED2027`

Repositório de trabalho do **@ubatubareage** (jornalismo local de Ubatuba e Litoral Norte de SP).
Aqui o Claude e o Muse produzem **carrosséis** e **stories**, e o Elton só aprova no fim.
Publicar no Instagram é sempre do Elton.

## O fluxo

1. **Radar**: pesquisa do que está em alta e crescendo em Ubatuba e no Litoral Norte. Claude e Muse pesquisam em horários alternados, no mesmo formato, em `radar/`. Depois o Claude cruza as duas e separa: em alta, crescendo, vale virar série. Horários em [AGENDA.md](AGENDA.md).
2. **Triagem**: cada pauta vira **Story** (notícia rápida do dia: trânsito, chuva, aviso, evento hoje; 1 a 3 telas; 1 rodada de revisão) ou **Carrossel** (assunto que pede explicação e vale por semanas; no máximo 3 rodadas). Fica em `pautas/`.
3. **Redação + Controle**: texto apurado, com fontes, já no formato do Template Ubatubareage 1 (só os blocos `CONFIG` e `SLIDES` mudam).
4. **Muse**: busca imagens de qualidade, sempre com crédito de cada imagem, encaixa no carrossel e sobe no repositório. Regras em [MUSE.md](MUSE.md).
5. **Revisão automática Claude ↔ Muse**: o Muse marca o post como `pronto`; o Claude confere contra [CRITERIOS.md](CRITERIOS.md) e comenta ajustes; o Muse corrige. Quando passa, sobe para o Elton.
6. **Elton aprova** com roteiro validado e imagens no carrossel, e publica.

## Como a revisão acontece (e por que assim)

A revisão usa **arquivos no próprio repositório** (`STATUS.md` em cada post e uma ficha em `revisao/`), não issues nem pull requests, porque qualquer agente que lê e escreve arquivos consegue seguir, sem depender da API do GitHub nem de permissões de revisão.

## Economia de tempo e de token

- Os agentes são **arquivos de instrução** em `agentes/` e `MUSE.md`, não sessões separadas: quem roda lê só o arquivo do seu papel.
- O template é fixo: só `CONFIG` e `SLIDES` mudam, nada de redesenhar.
- O Claude só revisa quando existe algum post com `estado: pronto`. Sem nada pronto, a rodada termina na hora.
- Cada rodada de revisão lista só o que falhou, nunca reescreve o post inteiro.

## Estrutura de pastas

```
README.md          este arquivo
AGENDA.md          horários propostos (pesquisa e publicação), com fontes
MUSE.md            o que o Muse faz, onde salva, como marca pronto e responde revisão
CRITERIOS.md       o que conta como validado
agentes/           radar.md · redacao.md · controle.md
radar/             pesquisas datadas (AAAA-MM-DD-claude.md, AAAA-MM-DD-muse.md, AAAA-MM-DD-comparacao.md)
pautas/            triagem do dia (AAAA-MM-DD.md): o que vira story e o que vira carrossel
carrosseis/        uma pasta por post (AAAA-MM-DD-assunto/)
stories/           uma pasta por story (template 9:16 ainda pendente)
revisao/           uma ficha por post com as rodadas de revisão
aprovados/         posts que o Elton aprovou
templates/         sala-da-redacao.html (painel) · template-ubatubareage-1.html (carrossel 3:4)
```

### Dentro de um post

```
carrosseis/2026-12-15-duplicacao-rio-santos/
  STATUS.md        estado e rodada (ver CRITERIOS.md)
  roteiro.md       texto apurado, slide a slide, com fontes
  carrossel.html   cópia do template com CONFIG e SLIDES preenchidos
  creditos.md      uma linha por imagem: arquivo, autor, origem, link
  imagens/         as fotos usadas
```

## Painel

`templates/sala-da-redacao.html` mostra a redação. Os dados ficam no bloco `dash-data` (JSON) dentro do arquivo, e o Muse atualiza esse bloco a cada etapa. Não mexa no resto do arquivo.
