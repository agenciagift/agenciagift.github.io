# Agência Gift (site) — instruções para sessões de IA

Site estático **Jekyll** publicado no GitHub Pages (domínio agenciagift.github.io).

## Comandos
- Preview local exige Ruby 3.2 ou mais novo (o `Gemfile.lock` pede; com 3.1 o `bundle install` falha). No Mac, há um instalado pelo Homebrew.
- `bundle install` — instala as gems (Gemfile usa `github-pages`, mesma versão do GitHub Pages)
- `bundle exec jekyll serve` — preview local (http://127.0.0.1:4000)
- `bundle exec jekyll build` — deve terminar sem erro antes de qualquer commit
- `_site/` é artefato de build (não rastreado): **nunca editar nem commitar**.

## Estrutura
- `_config.yml` — título, URL e plugins (mudar exige reiniciar o `serve`).
- `_layouts/`, `_includes/`, `_sass/` — tema; `index.html` e demais páginas na raiz.
- Comunidade de desenvolvedores; foco desde 18/12/2026: só texto semanal no site e conversa no grupo, sem venda, curso, vídeo nem mentoria (histórico em `~/.claude/plans/detalhes/agenciagift.md`; produção em `docs/plano-producao-conteudo.md`; calendário e mensagens do grupo em `agenciagift/comunidade`). Discord foi removido do site.

## Site
Template do Histeregue Podcast (`histeregue.github.io`): slider, categorias, RSS. Posts em `_posts/` (modelo e fluxo em `docs/plano-producao-conteudo.md`). Ambiente do GitHub Pages, plugins permitidos e o que o site usa: `docs/github-pages-ambiente.md`. Rebranding encerrado em 18/12/2026: a identidade visual atual fica como está.

## Regras
1. **Commit e push direto na branch padrão, sem pedir OK** (autorizado pelo João; vale a regra global em `~/.claude/CLAUDE.md`). Se o build do Pages falhar ou houver regressão, corrija ou reverta na hora.
2. **Nunca inventar fato** (serviços, preços, endereços, números, depoimentos): o conteúdo vem do cliente; se faltar dado, pergunte.
3. **Sem dado sensível no repositório:** senhas, chaves, CPF/RG, dados pessoais de clientes ou usuários, mentorados e membros. Repositório público: dado de mentoria fica no repositório privado `mentorias` (pausado). Trava: `scripts/pre-commit` (instalar com `cp scripts/pre-commit .git/hooks/pre-commit`). O gift é dono do site e da comunidade (grupo do WhatsApp); o João coordena o acesso ao WhatsApp; fronteira entre projetos em `~/.claude/plans/README.md`.
4. Mudança mínima e reversível; confirmar antes de apagar páginas, mudar `CNAME` ou domínio.
