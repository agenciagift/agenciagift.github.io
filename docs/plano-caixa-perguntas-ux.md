# Caixa de perguntas dentro do site

Publicada em 06/11/2026. Não é publicado no site (`docs/` está em `exclude`). Objetivo: a pessoa escreve, envia e vê a confirmação sem sair da página nem se identificar (sem nome, e-mail ou login).

## Como funciona
`_includes/caixa-perguntas-form.html` envia um POST ao `formResponse` do Google Forms dentro de um iframe oculto. A resposta vem de outro domínio e **o site não consegue lê-la**: o `load` do iframe dispara mesmo se o Forms recusar ou a rede cair, por isso a validação é feita antes, no cliente. Sem JavaScript, o envio abre a confirmação do Google em outra aba. Estilos em `_sass/_forms.scss`.

Campos: pergunta (obrigatória) e "Sobre o quê é?" (opcional; o Forms rejeita valor diferente do texto exato das opções).

## Estado
- **Onde aparece:** fim de cada post e página **Conteúdos** (versão **compacta**, `compacta=true`); página **`/enviar-pergunta/`** (versão completa, fora da navegação). A página **Entrar** mantém um botão que leva a `/enviar-pergunta/`.
- **Compacta:** nasce só com título e uma caixa de texto (sem selo, introdução, assuntos nem botão); ao focar no campo, expande com transição (altura do campo e fade do resto) e rola até o botão. Só recolhe ao **clicar fora** da caixa, e apenas se estiver vazia, sem assunto e sem erro; depois do envio, clicar fora volta ao estado inicial. Sem JavaScript aparece completa.
- **Envio:** iframe oculto com `sandbox="allow-forms"`; confirmação otimista (o site não lê a resposta do Google). Antes de 3 s na página o envio espera em silêncio e sai sozinho. Honeypot, intervalo de 30 s (`localStorage`), 1000 caracteres, sem internet e demora de 15 s tratados com o link do formulário original como reserva.
- **Assunto:** opção única (rádio) e opcional; clicar na opção marcada desmarca. Contador só aparece a partir de 800 caracteres. Ctrl/Cmd+Enter envia.
- **Métrica (GoatCounter):** `caixa-aberta` (primeiro foco) e `caixa-enviada` (sem texto).
- **Configuração:** `_config.yml` guarda `caixa_perguntas_form_url`, `caixa_perguntas_campo_pergunta`, `caixa_perguntas_campo_assunto` e `caixa_perguntas_url` (reserva). As opções de assunto ficam no include.
- **Conferência:** `python3 scripts/conferir-caixa.py` compara os códigos `entry` e as opções do Forms público com o site; rodar antes de publicar e na checagem semanal.
- **Cuidado de código:** o layout `compress.html` junta tudo em uma linha; no `<script>` só comentários `/* */` e sempre ponto e vírgula.
- **Divulgação:** anúncios e mensagens usam `https://agenciagift.github.io/enviar-pergunta/` (não o `forms.gle`); a mensagem fixada (repositório privado `agenciagift/comunidade`, `mensagens/fixadas/02-caixa-de-perguntas.md`) já usa o link do site.
- Os eventos do GoatCounter só aparecem com uso real na versão publicada.

## Riscos
- Editar o Forms (recriar pergunta, trocar opção) muda os códigos `entry.N` e o envio falha **em silêncio**: rode `scripts/conferir-caixa.py`.
- Se o Google mudar o `formResponse`, o link do formulário original é a reserva.
- Spam sem solução pelo honeypot e intervalos: voltar ao botão que abre o Google Forms.
- Falha de rede não detectada: melhoria possível é `fetch` com `mode: 'no-cors'` no lugar do iframe.
