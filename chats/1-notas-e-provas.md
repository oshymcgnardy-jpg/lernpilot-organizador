# Chat 1 · Notas e Provas (rascunho)

## Trabalho

Rascunho de design do simulador de notas dentro do School Hub (Notas e Provas). É o modelo de UI para as outras áreas que o Kita vai desenhar.

## Onde está

- Pasta: `docs/design/simulacao-de-notas/` (páginas soltas em HTML, CSS e JS, sem build; o app React não foi tocado).
- Link para ver: https://claude.ai/artifact/UR19EKbe7wYnUVhuJm1LzH
- Branches empilhados, cada um contém o anterior. Só o #15 aponta para `main`.

| Pedido | Branch | O que tem |
| --- | --- | --- |
| #15 | `rascunho/simulacao-de-notas-design` | Modelo aprovado, arquivo único |
| #36 | `rascunho/simulacao-modelo-celular` | Modelo de celular |
| #37 | `rascunho/simulacao-modelo-computador` | Modelo de computador |
| #31 | `rascunho/simulacao-celular-e-computador` | Reconhecimento do aparelho |
| #32 | `rascunho/simulacao-configuracoes` | Engrenagem, claro/escuro |
| #33 | `rascunho/simulacao-tela-inicial` | Tela de entrada, sem login |
| #34 | `rascunho/simulacao-estatisticas` | Estatísticas, gráfico por matéria |
| #38 | `rascunho/simulacao-responsivo` | Layout troca pela largura da tela |
| #39 | `rascunho/simulacao-ajustes-do-time` | Ajustes pedidos pelo Ícaro e pelo JP |

## Feito

- Tudo da tabela acima, enviado ao GitHub.
- Último estado (#39): simulador começa fechado; seletor de matéria mostra "Nome · média" e substituiu "Ver todas as matérias"; barra de baixo arredondada e flutuante, fundo sólido.

## Em aberto

- Nunca foi conferido num celular de verdade. Em especial: se a página abre clara no Samsung (correção da "moldura").
- Sobrou código sem uso da antiga lista "Ver todas as matérias"; tirar quando o time fechar o design.
- Nenhum pedido recebeu revisão ou comentário do time até 20/12/2026.

## Próximo passo

Esperar o retorno do time sobre o #39.
