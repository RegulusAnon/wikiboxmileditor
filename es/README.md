# Wikibox — editor de fichas de conflictos militares

Un editor de fichas (infobox) de conflictos militares al estilo de Wikipedia (hasta 4 beligerantes), con exportación de solo la ficha en PNG y exportación a wikitexto.

Sitio: https://regulusanon.github.io/wikiboxmileditor/es/

Otros idiomas: [English](../) · [Português](../pt/) · [Русский](../ru/) · [Français](../fr/)

- `index.html` — la aplicación en español
- `../flags/` — paquetes de banderas (JSON), compartidos por todas las versiones

Es un sitio estático: no necesita servidor ni compilación. Si abres `index.html` directamente desde el disco (file://), las banderas no se cargan; sirve la carpeta con un servidor (por ejemplo, `python3 -m http.server`).

La exportación a wikitexto genera el código de la plantilla `{{Infobox military conflict}}` de la Wikipedia en inglés.

## Créditos de las banderas

- Banderas de países y otras (`flags/twemoji.json`): Twemoji © Twitter, Inc. y colaboradores, CC BY 4.0.
- Históricas, Segunda Guerra Mundial, organizaciones, naciones no reconocidas y sin Estado, Strangereal (`historical`, `ww2`, `orgs`, `stateless`, `strangereal`): Wikimedia Commons — cada archivo tiene su propia licencia; revisa su página. Las banderas de la ONU y la olímpica tienen restricciones de uso.
- Ace Combat (parte de `strangereal.json`): Ace Combat Wiki (wiki.gg); arte del juego de Bandai Namco.
- TNO (`flags/tno.json`): The New Order Wiki (wiki.gg) y Wikimedia Commons; arte de los creadores del mod The New Order: Last Days of Europe.
