# Wikibox

Editor de infobox de conflitos no estilo da Wikipédia (até 4 beligerantes), com exportação em PNG e wikitexto.
Military conflict infobox editor in Wikipedia style (up to 4 belligerents), with PNG and wikitext export.

- `index.html` — versão em português
- `en/index.html` — English version
- `flags/` — pacotes de bandeiras / flag packs (JSON)

É um site estático: não precisa de servidor nem de build. Basta hospedar a pasta (GitHub Pages, Netlify, Cloudflare Pages…).
Abrir o `index.html` direto do computador (file://) não carrega as bandeiras; use um servidor, por exemplo `python3 -m http.server`.

## Créditos das bandeiras / Flag credits

- Países e outras (`flags/twemoji.json`): Twemoji © Twitter, Inc. e colaboradores, licença CC BY 4.0.
- Históricas, Segunda Guerra, Organizações, Não reconhecidas, Strangereal (`historical`, `ww2`, `orgs`, `stateless`, `strangereal`): Wikimedia Commons — cada arquivo tem sua própria licença; confira a página do arquivo. As bandeiras da ONU e a olímpica têm restrições de uso.
- Ace Combat (parte de `strangereal.json`): Ace Combat Wiki (wiki.gg); arte de jogo da Bandai Namco.
- TNO (`flags/tno.json`): The New Order Wiki (wiki.gg) e Wikimedia Commons; arte dos criadores do mod The New Order: Last Days of Europe.
