---
title: "Sem medo de perguntar: o que é hospedagem e como meu site vai para o ar?"
image: /media/fundo-padrao.jpg
image_alt: "Fundo padrão da Agência Gift"
categories: [sem-medo-de-perguntar]
---
{% comment %}
RASCUNHO do Claude (29/12/2026), tema: backlog do calendário de janeiro ("o que é hospedagem"). Não publicado, sem data.
Antes de publicar: confirmar o tema com o João e trocar a capa.
Fontes conferidas em 29/12/2026:
- MDN, "What is a web server?" (o servidor guarda os arquivos do site e os envia ao navegador; um servidor dedicado fica sempre conectado; "static web server" envia os arquivos como estão; resposta 404 quando não acha): https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_web_server
- GitHub Docs, "What is GitHub Pages?" (hospedagem de sites estáticos a partir de um repositório; no plano gratuito, repositório público): https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
A comparação com a loja é só analogia; "meu-primeiro-site" é fictício.
{% endcomment %}
Você criou sua primeira página, ela abre bonita no seu computador, e aí mandou o caminho do arquivo para um amigo. Não funcionou. O que falta é a hospedagem.

## A resposta curta
**Hospedagem** é guardar os arquivos do seu site em um computador que fica ligado e conectado à internet, pronto para entregá-los a quem pedir. Esse computador, junto com o programa que responde aos pedidos, é o **servidor web**. Segundo a MDN, a documentação de referência da web, quando alguém acessa um endereço, o navegador pede o arquivo e o servidor o envia de volta. Se ele não encontra, responde com o famoso erro 404.

## Uma analogia
A página no seu computador é um cartaz guardado **dentro da sua casa**: só quem está lá vê. Hospedar é pendurar o cartaz em uma vitrine na rua, aberta a qualquer hora. A analogia falha em um ponto: cada visitante recebe uma cópia dos arquivos, não olha o original.

## Um exemplo do dia a dia
Imagine uma pasta chamada `meu-primeiro-site`, com um arquivo `index.html`. Você envia essa pasta para um serviço de hospedagem e ele devolve um endereço. A partir daí, o amigo abre o endereço no celular, mesmo com o seu computador desligado.

## Precisa pagar?
Para começar, não necessariamente. O **GitHub Pages**, por exemplo, publica sites feitos de HTML, CSS e JavaScript direto de um **repositório**, que é a pasta do projeto guardada no GitHub. A documentação chama esse tipo de site de estático: os arquivos são entregues prontos. No plano gratuito, o repositório precisa ser público, então nunca coloque lá senha ou dado pessoal.

Site com cadastro e login pede mais do que isso, porque precisa de um programa rodando no servidor e de um **banco de dados**, o lugar organizado onde o programa guarda as informações.

## E o endereço?
O nome que você digita é o **domínio**. Domínio e hospedagem são coisas diferentes: um é o endereço, o outro é o lugar. Um domínio próprio costuma ser pago e é opcional no começo.

## Por onde começar?
Leia "What is GitHub Pages?" na documentação do GitHub (docs.github.com) e publique uma página simples, com um título e um parágrafo. Se você ainda não conhece o Git, veja [o que é Git e por que usar]({% post_url 2026-11-04-o-que-e-git-e-por-que-usar %}).

Ficou alguma dúvida? Mande a próxima pergunta no grupo: ela pode virar o próximo texto.
