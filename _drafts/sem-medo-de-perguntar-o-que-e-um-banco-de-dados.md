---
title: "Sem medo de perguntar: o que é um banco de dados?"
image: /media/fundo-padrao.jpg
image_alt: "Fundo padrão da Agência Gift"
categories: [sem-medo-de-perguntar]
---
{% comment %}
RASCUNHO do Claude (30/11/2026), tema candidato da enquete de 23/11. Não publicado.
Antes de publicar: confirmar o tema vencedor com o João, conferir os fatos em fonte oficial
(documentação do PostgreSQL e do SQLite, MDN) e trocar a capa. Sem prefixo "Claude aqui: " quando aprovado.
{% endcomment %}
Você já se perguntou onde um site guarda o seu cadastro para que ele ainda esteja lá quando você volta, no dia seguinte? A resposta, na maioria das vezes, é um banco de dados.

## A resposta curta
Um **banco de dados** é um lugar organizado onde um programa guarda informações para não perdê-las quando a página fecha ou o computador desliga. Além de guardar, ele permite **buscar, mudar e apagar** essas informações de forma rápida e segura.

## Uma analogia
Pense em uma **planilha bem organizada**. Cada **aba** guarda um assunto (alunos, aulas, pagamentos). Cada **linha** é um registro (uma pessoa, uma aula). Cada **coluna** é um dado daquele registro (nome, e-mail, data). Em muitos bancos de dados, o formato é exatamente esse: tabelas, linhas e colunas.

A diferença para a planilha do seu computador é que o banco foi feito para ser usado por programas, por muita gente ao mesmo tempo, sem que uma pessoa estrague o trabalho da outra.

## Um exemplo do dia a dia
Imagine o cadastro de alunos de um curso online:

| nome | e-mail | aula atual |
|---|---|---|
| Ana | (guardado no banco) | 3 |
| Bruno | (guardado no banco) | 1 |

Quando você entra e o site diz "continue da aula 3", o programa foi até o banco, procurou a sua linha e leu a aula atual. Quando você termina a aula 4, ele escreve o novo valor lá. Sem o banco, tudo isso se perderia ao fechar a página.

## Quem fala com o banco?
O **back-end** (a parte que roda por trás, que você viu em [front-end, back-end e full stack]({% post_url 2026-11-10-front-end-back-end-e-full-stack %})). O que você vê na tela pede algo por meio de uma API (veja [o que é uma API]({% post_url 2026-11-02-sem-medo-de-perguntar-o-que-e-uma-api %})), e o back-end busca ou grava no banco.

## Nomes que você vai ouvir
- **SQL:** a linguagem usada para conversar com muitos bancos ("me traga os alunos da aula 3").
- **PostgreSQL, MySQL, SQLite:** exemplos de bancos de dados desse tipo.
- Há também outros jeitos de guardar dados, que não usam tabelas; por enquanto, a ideia da planilha já ajuda muito.

## Por onde começar?
Um bom primeiro passo é criar uma tabela pequena (de livros, filmes ou tarefas) em um banco simples como o SQLite e treinar buscar e mudar linhas. Não precisa decorar nada: consultar a documentação faz parte do trabalho de qualquer pessoa da área.

**Ficou alguma dúvida?** Mande a próxima pergunta básica pela caixa de perguntas ou no grupo do WhatsApp. Aqui ninguém é ridicularizado por perguntar o básico.
