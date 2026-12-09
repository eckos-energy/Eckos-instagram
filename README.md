# Eckos Energy · publicação no Instagram

Automação que publica no Instagram (@eckos.energy) os posts que o Gabriel aprovou.

- `fila/<CÓDIGO>/`: posts aprovados esperando o horário. Cada pasta tem `post.json` (legenda, texto alternativo, horário) e as imagens `01.jpg`, `02.jpg`…
- `publicados/<CÓDIGO>/`: posts que já foram ao ar, com `resultado.json` (id e link).
- A cada 15 minutos o GitHub Actions confere a fila e publica o que já passou do horário.
- Se algo der errado, a pasta do post ganha um `erro.json` e o GitHub manda e-mail avisando. Para tentar de novo, apague o `erro.json`.

Segredos do repositório (Settings → Secrets and variables → Actions):
- `IG_TOKEN`: token da API do Instagram (obrigatório).
- `GH_PAT`: token do GitHub com permissão de escrever segredos neste repositório (opcional; com ele o token do Instagram é renovado sozinho toda semana).

As imagens ficam públicas neste repositório porque a API do Instagram exige um endereço público para buscá-las.

## Aprovação pelo calendário
Os posts ficam em `fila/<CÓDIGO>/` com `aprovado: false`. Quando o Gabriel muda o status para **Aprovado** no calendário de posts do claude.ai, uma tarefa agendada roda `scripts/sincronizar.py` (de hora em hora, das 6h13 às 22h13), copia legenda, texto alternativo, data e horário para o `post.json`, marca `aprovado: true` e dá push. O Actions publica no horário marcado. Cada post tem a data e o horário escolhidos pelo Gabriel no calendário (padrão 07:50); se ele mudar a data ou o horário de um post que já está na fila, a próxima rodada atualiza o `post.json`. Se o status voltar para Para aprovar antes do horário, o post é segurado. Aprove com pelo menos 1 hora de antecedência.

## Artigos do site (eckos.energy)
Cada notícia aprovada também vira um artigo no site, com o mesmo código do post (ex.: N04).
- Regras de escrita e campos do calendário: `site/REGRAS-ARTIGOS.md`.
- `site/fila/<CÓDIGO>/`: `artigo.json` (texto em Markdown, SEO, horário) e `capa.jpg` (imagem destacada).
- `site/publicados/<CÓDIGO>/resultado.json`: id e link do artigo publicado.
- A liberação de hora em hora roda `scripts/sincronizar_artigos.py` com a coleção `artigos` do calendário; o Actions (`publicar-site.yml`) publica pela API do WordPress a cada 30 minutos.
- Status `rascunho` no calendário cria um rascunho no WordPress para revisão, sem publicar.
- Segredos: `WP_URL`, `WP_USER` e `WP_APP_PASSWORD` (senha de aplicativo do usuário eckos.automacao, função Editor).

## Imagens que faltam na fila (renderização automática)
Se um post foi aprovado no calendário mas não tem `fila/<CÓDIGO>/`, a liberação de hora em hora gera as imagens sozinha:
baixa os `.dc.html` do canvas (campo `arquivos` do post) e os blobs usados, roda
`python3 scripts/renderizar.py render <CÓDIGO> <pasta_canvas> <pasta_blobs> <arquivos...>` (JPEG 1080×1350, fonte Montserrat local em `scripts/fontes/`)
e depois `scripts/sincronizar.py` de novo. `python3 scripts/renderizar.py blobs <pasta_canvas> <arquivos...>` lista os blobs necessários.

Post aprovado com data/hora que já passou (mais de 30 min) não é liberado: aparece em `data_passada` e espera o Gabriel escolher uma data nova.
