# Plano de produção de conteúdo da Agência Gift

Plano operacional (como produzir e publicar). **Desde 18/12/2026 vale só texto semanal no site e conversa no grupo do WhatsApp**: sem vídeo, live, mentoria aberta, curso nem monetização (histórico em `~/.claude/plans/detalhes/agenciagift.md`). Calendário e mensagens do grupo ficam no repositório privado `agenciagift/comunidade`. Este arquivo não é publicado no site (`docs/` está em `exclude` no `_config.yml`).

## Objetivo
Responder ao que a comunidade pede: **onde e o que estudar, carreira, e um lugar seguro para perguntas básicas**, com constância e pouco tempo (cerca de 7 h por semana no máximo). Todo conteúdo é acolhedor para iniciantes.

## Princípios
1. **Pergunta básica é bem-vinda.** Nenhum conteúdo ridiculariza dúvida; linguagem sem jargão, com uma analogia e um exemplo.
2. **Nada inventado:** fato, número, preço, vaga ou depoimento só com fonte; o que não foi verificado é marcado e não vai ao ar.
3. **Privacidade:** pergunta da caixa anônima nunca cita quem perguntou; história de membro só com consentimento por escrito; sem dado pessoal.
4. **Um tema, um texto:** o mesmo tema serve ao post, ao verbete do glossário e à mensagem do grupo.
5. **Acessível:** `alt` em imagem, contraste, linguagem simples.

## Categorias do site (as mesmas tags do grupo)
`sem-medo-de-perguntar` · `estudo` (trilhas) · `carreira` · `ingles-ti` · `ia` · `vagas` · `historias`.

## Formatos
| Formato | Tamanho | Onde publica | Frequência |
|---|---|---|---|
| Post "Sem medo de perguntar" (1 pergunta, 1 resposta) | 300 a 500 palavras | site e grupo | semanal |
| Trilha de estudo (guia por objetivo) | 1 página | site | uma por trimestre |
| Glossário (verbete curto) | 80 a 150 palavras | site | 1 a 2 por semana, nascem das perguntas |
| Enquete | 1 pergunta | grupo | semanal |
| Vagas | lista | grupo | semanal |

## Orçamento de tempo semanal (até 7 h)
| Atividade | Tempo |
|---|---|
| Caixa de perguntas: ler, escolher, responder 3 a 5 | 1 h |
| Escrever o post da semana e o verbete | 2 h |
| Revisar, publicar e avisar no grupo | 1 h |
| Vagas e enquete | 0,5 h |
| Planejar a semana seguinte | 0,5 h |

Se faltar tempo, corta-se o verbete, nunca a caixa de perguntas: é o que alimenta o resto.

## Pipeline (do tema ao ar)
1. **Entrada:** caixa de perguntas, enquete, pedidos no grupo.
2. **Triagem (sexta):** escolher o tema da semana seguinte; descartar duplicata (consulte o glossário).
3. **Rascunho:** post em `_drafts/` com o front matter abaixo; checagem de fatos e de jargão.
4. **Revisão:** uma pessoa que não escreveu lê como iniciante ("entendi sem pesquisar?").
5. **Publicação:** mover para `_posts/` com a data; conferir o build; avisar no grupo.
6. **Medir (mensal):** perguntas recebidas, posts publicados, visualizações, participação de iniciantes.

Modelo de post:
```yaml
---
title: "O que é uma API?"
categories: [sem-medo-de-perguntar]
image: /media/api.jpg            # capa e og:image (jekyll-seo-tag); sem ela vale /media/fundo-padrao.jpg
image_alt: "Descrição da foto"   # texto alternativo da capa (acessibilidade)
audio:                           # opcional (episódio em áudio)
---
```
Capas ficam em `media/` e passam por `sh scripts/otimizar-imagens.sh`. Ambiente do GitHub Pages e plugins: `docs/github-pages-ambiente.md`.
Estrutura do texto: a pergunta como o iniciante faria; resposta em 1 parágrafo; analogia; exemplo mínimo; "onde ir depois" (1 link confiável); convite para mandar a próxima pergunta.

## Calendário
O calendário semanal e os temas ficam em `agenciagift/comunidade` (`calendario/`), com rascunhos em `_drafts/` aqui. O "primeiro mês" de novembro/2026 (API, Git, front-end/back-end, mensagem de erro) já foi cumprido e encerrado.

## Papéis (rodízio de voluntários)
Editor da semana (escolhe o tema), redator, revisor-iniciante e quem responde a caixa. Meta: 2 a 3 pessoas por papel para não depender de uma só (hoje poucos escrevem quase tudo). Quando houver voluntários, listar aqui o papel, sem dados pessoais.

## Checklist antes de publicar
- [ ] Fatos e links conferidos; nada inventado.
- [ ] Sem dado pessoal nem pergunta identificável.
- [ ] Linguagem sem jargão ou jargão explicado.
- [ ] `alt`, legenda e contraste.
- [ ] Build do Jekyll sem erro; links testados.
- [ ] Aviso no grupo com o link.

## Medidas (mensal)
Perguntas recebidas na caixa; posts publicados contra o plano; visualizações; participação de iniciantes no grupo; resposta à pesquisa "encontrou o que queria?".
