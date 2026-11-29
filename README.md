# Wikibox — military conflict infobox editor

A Wikipedia-style military conflict infobox editor (up to 4 belligerents), with box-only PNG export and wikitext export.

Live: https://regulusanon.github.io/wikiboxmileditor/

Also available in: [Português](pt/) · [Русский](ru/) · [Français](fr/) · [Español](es/)

- `index.html` — the app (English)
- `pt/`, `ru/`, `fr/`, `es/` — Portuguese, Russian, French and Spanish versions, each with its own README
- `flags/` — flag packs (JSON), shared by all versions

It is a static site: no server or build step. Opening `index.html` straight from disk (file://) will not load the flags; serve the folder instead (e.g. `python3 -m http.server`).

## Flag credits

- Countries and other flags (`flags/twemoji.json`): Twemoji © Twitter, Inc. and contributors, CC BY 4.0.
- Historical, World War II, organizations, unrecognized/stateless, Strangereal (`historical`, `ww2`, `orgs`, `stateless`, `strangereal`): Wikimedia Commons — each file has its own license; check its file page. UN and Olympic flags carry usage restrictions.
- Ace Combat (part of `strangereal.json`): Ace Combat Wiki (wiki.gg); game artwork by Bandai Namco.
- TNO (`flags/tno.json`): The New Order Wiki (wiki.gg) and Wikimedia Commons; artwork by the creators of the mod The New Order: Last Days of Europe.
