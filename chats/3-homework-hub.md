# Chat 3 · Design da página de lições (Homework Hub)

## Trabalho

Desenhar a página de lições e tarefas do School Hub, no mesmo estilo do rascunho de Notas e Provas, que é o modelo de UI.

## Ponto de partida

- Modelo de UI: `docs/design/simulacao-de-notas/` no branch `rascunho/simulacao-ajustes-do-time` (#39). Reaproveitar cores, tipografia, cartões, barra de baixo, tela de entrada e configurações.
- No modelo, a barra de baixo já tem a ala "Lições", ainda vazia.
- As regras de tarefas e datas ficam no módulo `school-hub` do app e são do Ícaro. O design não reinventa essas regras; qualquer dúvida sobre o que a página pode mostrar, perguntar ao Ícaro pelo Kita.

## Ainda não definido (perguntar ao Kita antes de desenhar)

- O que a página precisa mostrar primeiro: lições de hoje, da semana, atrasadas?
- De onde vêm as lições no rascunho: só exemplos fictícios, por enquanto.
- Se fica no mesmo rascunho (nova ala) ou numa pasta separada em `docs/design/`.

## Regras específicas

- Classroom, Google Tasks, Calendar e Apple ainda não estão ligados de verdade; não desenhar como se estivessem funcionando.
- Branch novo e separado, pedido que não aponta para `main`.

## Feito

Nada ainda.

## Próximo passo

Olhar o que o app já tem de lições em `main` e no modelo, e fazer ao Kita as perguntas acima.

## Recado do chat 0 (22/12/2026)

O Kita estava sem computador e duas mudanças pequenas foram feitas pelo chat 0, direto na página publicada: https://claude.ai/artifact/JQ72LZG9qwxuBPwFahHag1

- A última versão do chat 3 era `1797965530-9329`. Tudo que veio depois é do chat 0; usar sempre a versão publicada mais nova.
- Pedido do Ícaro, feito em `licoes.js` e `licoes.css`: o cartão Atrasadas só aparece com hoje ou amanhã escolhido (`S.dia <= 1` em `partes()`). Nos outros dias ele se recolhe com animação (`sairAtrasadas`). O filtro Atrasadas continua mostrando todas.
- Em `licoes.js`: a busca agora ignora acentos ("funcoes" acha "funções"). A função `simples`, que já existia no teclado do filtro, virou `semAcento`, no topo do arquivo, e a função `partes()` também a usa.
- **Antes de publicar de novo, trazer o `licoes.js` e o `licoes.css` publicados para a pasta local**, senão as mudanças se perdem.
- O trabalho do Homework Hub ainda não está no GitHub. O Kita ainda não pediu para enviar.
- As seções "Feito" e "Próximo passo" acima estão desatualizadas; quem atualiza é o chat 3.
