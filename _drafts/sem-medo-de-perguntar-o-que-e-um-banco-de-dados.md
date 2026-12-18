---
title: "Sem medo de perguntar: o que é um banco de dados?"
image: /media/fundo-padrao.jpg
image_alt: "Fundo padrão da Agência Gift"
categories: [sem-medo-de-perguntar]
---
{% comment %}
RASCUNHO do Claude (revisado em 18/12/2026), tema candidato da enquete de 23/11. Não publicado.
Antes de publicar: o João confirma o tema e troca a capa. Sem prefixo "Claude aqui: " quando aprovado.
Fontes conferidas em 18/12/2026:
- MDN, "Client-server overview" (sites dinâmicos guardam dados em um banco de dados; o servidor busca ali os dados e monta a página): https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Client-Server_overview
- SQLite, "About SQLite" (SQLite é um mecanismo de banco de dados SQL, sem processo de servidor separado): https://www.sqlite.org/about.html
- SQLite, "Appropriate Uses For SQLite" (um banco SQLite é um único arquivo; cita MySQL, PostgreSQL, Oracle e SQL Server como bancos cliente/servidor): https://www.sqlite.org/whentouse.html
Não verificado em fonte oficial (uso comum, conferir se quiser manter): a comparação com planilha (é analogia, não definição).
{% endcomment %}
Você já se perguntou onde um site guarda o seu cadastro para que ele ainda esteja lá quando você volta, no dia seguinte? Na maioria das vezes, a resposta é um banco de dados.

## A resposta curta
Um **banco de dados** é um lugar organizado onde um programa guarda informações para não perdê-las quando a página fecha ou o computador desliga. Além de guardar, ele permite achar e mudar essas informações com facilidade. A MDN, a documentação de referência da web, explica que um site que monta cada página a partir dos dados do pedido (um "site dinâmico") guarda esses dados em um banco, em vez de um arquivo para cada página.

## Uma analogia
Pense em uma **planilha bem organizada**. Cada aba guarda um assunto (alunos, aulas), cada linha é um registro (uma pessoa) e cada coluna é um dado dela (nome, aula atual). A analogia vale para muitos bancos, mas não para todos: o banco é feito para ser usado por programas, não por uma pessoa clicando em células.

## Um exemplo do dia a dia
Imagine o cadastro fictício de um curso online:

| nome | aula atual |
|---|---|
| Ana | 3 |
| Bruno | 1 |

Quando a Ana entra e o site diz "continue da aula 3", o servidor foi ao banco, buscou a linha dela e montou a página com esse dado. Ao terminar a aula 4, o programa grava o novo valor lá. É o mesmo caminho que a MDN descreve: o servidor recebe o pedido, busca os dados no banco e devolve a página pronta.

## Ligação com o que já publicamos
Quem conversa com o banco é o **back-end**, a parte que roda por trás, que explicamos em [front-end, back-end e full stack]({% post_url 2026-11-10-front-end-back-end-e-full-stack %}). Os pedidos chegam por uma **API**, o "garçom" de [o que é uma API]({% post_url 2026-11-02-sem-medo-de-perguntar-o-que-e-uma-api %}).

## Nomes que você vai ouvir
- **SQL:** a linguagem usada em muitos bancos para pedir e alterar dados.
- **SQLite, PostgreSQL, MySQL:** exemplos de bancos SQL. O SQLite é o mais simples para treinar: não precisa de um servidor separado, e o banco é um único arquivo.

## Por onde começar?
Leia "About SQLite" (sqlite.org/about.html), baixe o SQLite e crie uma tabela pequena de filmes ou tarefas. Não precisa decorar nada: consultar a documentação faz parte do trabalho de quem programa.

**Ficou alguma dúvida?** Mande a próxima pergunta básica pela caixa de perguntas ou no grupo do WhatsApp. Aqui ninguém é ridicularizado por perguntar o básico.
