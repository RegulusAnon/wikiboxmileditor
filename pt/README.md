# Wikibox — editor de infobox de conflitos militares

Editor de infobox de conflitos militares no estilo da Wikipédia (até 4 beligerantes), com exportação só da caixa em PNG e exportação em wikitexto.

Site: https://regulusanon.github.io/wikiboxmileditor/pt/

Outros idiomas: [English](../) · [Русский](../ru/) · [Français](../fr/) · [Español](../es/)

- `index.html` — o aplicativo em português
- `../flags/` — pacotes de bandeiras (JSON), compartilhados por todas as versões

É um site estático: não precisa de servidor nem de build. Abrir o `index.html` direto do disco (file://) não carrega as bandeiras; 
Para isto, envie a pasta por um servidor (por exemplo, `python3 -m http.server`).

A exportação em wikitexto gera o código da predefinição `{{Infobox military conflict}}` da Wikipédia em inglês.

## Créditos das bandeiras

- Países e outras (`flags/twemoji.json`): Twemoji © Twitter, Inc. e colaboradores, licença CC BY 4.0.
- Históricas, Segunda Guerra Mundial, organizações, nações não reconhecidas e sem Estado, Strangereal (`historical`, `ww2`, `orgs`, `stateless`, `strangereal`): Wikimedia Commons — cada arquivo tem sua própria licença; confira a página do arquivo. As bandeiras da ONU e a olímpica têm restrições de uso.
- Ace Combat (parte de `strangereal.json`): Ace Combat Wiki (wiki.gg); arte de jogo da Bandai Namco.
- TNO (`flags/tno.json`): The New Order Wiki (wiki.gg) e Wikimedia Commons; arte dos criadores do mod The New Order: Last Days of Europe.

Powered by @ Pantheon Team
