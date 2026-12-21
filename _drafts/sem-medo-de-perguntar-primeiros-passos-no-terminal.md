---
title: "Sem medo de perguntar: o que é o terminal e por que se digita comando?"
image: /media/fundo-padrao.jpg
image_alt: "Fundo padrão da Agência Gift"
categories: [sem-medo-de-perguntar]
---
{% comment %}
Texto do Claude (revisado em 18/12/2026), tema candidato da enquete de 23/11. Aprovado pelo João em 18/12/2026; vai para _posts na data do aviso do grupo.
Fontes conferidas em 18/12/2026:
- MDN, "Command line crash course" (terminal é uma interface de texto; ls lista o conteúdo da pasta; cd muda de pasta; cuidado com rm, que apaga para sempre; sugere testar em uma cópia): https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup/Command_line
- GNU Coreutils, "pwd invocation" (pwd mostra o nome da pasta atual; a página da MDN não trata do pwd): https://www.gnu.org/software/coreutils/manual/html_node/pwd-invocation.html
Observação: nota sobre Windows aprovada pelo João em 21/12 (painel, tarefa gift-duvidas-joao): no PowerShell, `pwd`, `ls` e `cd` funcionam como apelidos; o resto dos comandos muda de nome.
{% endcomment %}
Você já viu alguém programando com uma tela preta cheia de texto e pensou: "por que não clica nos botões, como todo mundo?" A pergunta é justa, e a resposta ajuda a perder o medo dessa tela.

## A resposta curta
O **terminal** é uma janela onde você conversa com o computador por escrito. A MDN, a documentação de referência da web, o descreve como uma interface de texto para executar programas. Você digita um pedido (um **comando**), aperta Enter e o computador responde. Muitas ferramentas de programação, como o Git, são usadas assim.

## Uma analogia
Clicar é como **apontar com o dedo** para o que você quer. Digitar um comando é como **pedir por escrito**. Apontar é ótimo para coisas simples, mas escrever permite pedidos bem específicos ("liste só os arquivos desta pasta") e repetir o mesmo pedido quantas vezes quiser. A analogia falha em um ponto: o computador é muito literal, e uma letra errada faz ele não entender.

## Um exemplo do dia a dia
Imagine uma pasta de teste chamada `estudos`. Três comandos de **leitura** (só mostram, não mudam nada) já ensinam bastante em macOS e Linux:

- `pwd`: mostra o nome da pasta em que você está agora;
- `ls`: lista o que existe dentro dela;
- `cd estudos`: entra na pasta `estudos`.

**E no Windows?** O terminal padrão (PowerShell) aceita esses mesmos três comandos, `pwd`, `ls` e `cd`, então você consegue acompanhar este texto também por lá; só o formato do que aparece na tela é um pouco diferente. Outros comandos mudam de nome no Windows, por isso aqui ficamos nos três.

## Um cuidado
A própria MDN avisa: comandos simples quase não têm risco, mas outros, como o `rm`, apagam para sempre, sem lixeira. Por isso, comece só pelos comandos que leem e treine em uma pasta de teste, nunca na pasta dos seus documentos.

## Ligação com o que já publicamos
Quando [explicamos o Git]({% post_url 2026-11-04-o-que-e-git-e-por-que-usar %}), os comandos apareciam justamente no terminal. E, se uma mensagem de erro assustar, veja [como ler uma mensagem de erro]({% post_url 2026-11-10-como-ler-uma-mensagem-de-erro %}): ela quase sempre diz o que faltou.

## Por onde começar?
Leia o guia "Command line crash course", da MDN (developer.mozilla.org, em "Learn web development"). Depois abra o terminal do seu computador, digite `pwd`, depois `ls`, e pronto: você já usou o terminal.

Ficou alguma dúvida? Mande a próxima pergunta básica pela caixa de perguntas ou no grupo: aqui ninguém é ridicularizado por perguntar o básico.
