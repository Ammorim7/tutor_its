# Tutor de Lógica em Python

Sistema Tutor Inteligente (ITS) para estudantes que estão começando a programar. Ensina 18 conceitos de lógica de programação em Python, de variáveis até funções que percorrem listas.

Projeto da Unidade 3 de IMD0511 · IA Aplicada à Educação (IMD/UFRN), por Matheus de Amorim Santana e Carlos Henrique da Silva Guimaraes.

## Como usar

- **Online:** https://claude.ai/artifact/4726LeVmHzFZW1cbMQKTzW
- **No computador:** baixe `index.html` e abra no navegador. Fora da plataforma do Claude, o modelo de linguagem não está disponível, e o tutor confere as respostas pelo gabarito.

Uma sessão: informe um apelido, faça o diagnóstico de 12 questões, escolha um conceito liberado no grafo e responda às perguntas no chat. O botão "Pedir dica" mostra uma dica antes da resposta.

## Como funciona

Todo o tutor está em um único arquivo, `index.html`:

- **Modelo de domínio** (`CONC`): 18 conceitos com pré-requisitos, mais um exemplo resolvido (`EX`) e seis perguntas por conceito (`Q`).
- **Modelo de aluno** (`GANHO`, `liberadoN`, `faixaN`): uma nota de 0 a 100 por conceito.
  - Acerto no diagnóstico: +25.
  - No chat: acerto de primeira +15, acerto depois de dica +7, resposta parcial +5, erro depois da dica −5.
  - Um conceito está dominado a partir de 75 e só é liberado quando todos os seus pré-requisitos estão dominados.
- **Laço externo** (`proximoN`): sugere o conceito liberado e não dominado de menor nível e, no empate, de menor nota. Após dois erros seguidos, propõe rever o pré-requisito de menor nota.
- **Laço interno** (`responder`): respostas iguais ao gabarito são conferidas pelo código. As demais são avaliadas por um modelo Claude, que classifica a resposta e escreve a dica, mas nunca altera a nota.
- **Cenários simulados**: o painel no fim da página roda três alunos fictícios (acerta tudo, erra tudo, misto) no mesmo motor. Abrir a página com `#cenarios` roda os três direto.

O progresso não é salvo: ao recarregar a página, tudo recomeça. O repositório não contém chaves de API.
