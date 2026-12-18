---
title: "Sem medo de perguntar: HTML, CSS e JavaScript, quem faz o quê?"
image: /media/fundo-padrao.jpg
image_alt: "Fundo padrão da Agência Gift"
categories: [sem-medo-de-perguntar]
---
{% comment %}
RASCUNHO do Claude (18/12/2026), tema novo (backlog "HTML, CSS e JavaScript: quem faz o quê"). Não publicado.
Antes de publicar: o João confirma o tema e troca a capa. Sem prefixo "Claude aqui: " quando aprovado.
Fontes conferidas em 18/12/2026 (MDN, Learn web development):
- "Basic HTML syntax" (HTML é uma linguagem de marcação que diz aos navegadores como estruturar a página): https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax
- "What is CSS?" (CSS é uma linguagem de regras de estilo aplicadas a elementos da página): https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/What_is_CSS
- "What is JavaScript?" (linguagem que permite conteúdo que se atualiza, animação etc.; "terceira camada" das tecnologias padrão da web, depois de HTML e CSS): https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/What_is_JavaScript
Não verificado: o exemplo do botão é fictício e a analogia da casa é só analogia.
{% endcomment %}
Em todo curso de programação para a web aparecem três siglas: HTML, CSS e JavaScript. Parecem a mesma coisa, mas cada uma tem um trabalho diferente.

## A resposta curta
Segundo a MDN, a documentação de referência da web, as três são camadas das tecnologias padrão da web:

- **HTML** estrutura e dá sentido ao conteúdo: o que é título, parágrafo, imagem, link.
- **CSS** aplica o estilo: cores, tamanhos, espaços e posição.
- **JavaScript** faz a página reagir: atualizar conteúdo, animar imagens, controlar vídeo e áudio.

## Uma analogia
Pense em uma casa. O **HTML** é a construção: paredes, portas e janelas. O **CSS** é a pintura e a decoração. O **JavaScript** é a parte elétrica: acende a luz quando você aperta o interruptor. Uma casa só de paredes já existe, mas sem pintura nem luz é bem menos agradável. A analogia falha em um ponto: uma página pode funcionar só com HTML, e as outras camadas entram aos poucos.

## Um exemplo do dia a dia
Imagine um botão "Quero receber novidades" em uma página fictícia:

- o HTML diz que ali existe um botão e qual é o texto dele;
- o CSS decide que ele é verde, grande e com cantos arredondados;
- o JavaScript faz aparecer a mensagem "Obrigado!" quando alguém clica.

## Ligação com o que já publicamos
Essas três tecnologias rodam no navegador, o lado que a pessoa vê. É o **front-end** de [front-end, back-end e full stack]({% post_url 2026-11-10-front-end-back-end-e-full-stack %}). O que fica por trás, guardando dados, é o **back-end**.

## Por onde começar?
Comece pelo HTML: a página "Basic HTML syntax", da MDN (em "Learn web development"), mostra como escrever o primeiro parágrafo. Depois, na mesma ordem, CSS e JavaScript. Crie um arquivo de texto chamado `pagina.html`, escreva um parágrafo e abra no navegador: errar ali não estraga nada.

Ficou alguma dúvida? Mande a próxima pergunta básica pela caixa de perguntas ou no grupo: aqui ninguém é ridicularizado por perguntar o básico.
