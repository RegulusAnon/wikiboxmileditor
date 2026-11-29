# Wikibox — éditeur d’infobox de conflits militaires

Un éditeur d’infobox de conflits militaires dans le style de Wikipédia (jusqu’à 4 belligérants), avec export de l’infobox seule en PNG et export en wikicode.

Site : https://regulusanon.github.io/wikiboxmileditor/fr/

Autres langues : [English](../) · [Português](../pt/) · [Русский](../ru/) · [Español](../es/)

- `index.html` — l’application en français
- `../flags/` — packs de drapeaux (JSON), partagés par toutes les versions

C’est un site statique : ni serveur ni étape de compilation. Ouvrir `index.html` directement depuis le disque (file://) ne charge pas les drapeaux ; servez plutôt le dossier (par exemple `python3 -m http.server`).

L’export en wikicode produit le code du modèle `{{Infobox military conflict}}` de la Wikipédia en anglais.

## Crédits des drapeaux

- Drapeaux de pays et autres (`flags/twemoji.json`) : Twemoji © Twitter, Inc. et contributeurs, CC BY 4.0.
- Historiques, Seconde Guerre mondiale, organisations, nations non reconnues et sans État, Strangereal (`historical`, `ww2`, `orgs`, `stateless`, `strangereal`) : Wikimedia Commons — chaque fichier a sa propre licence ; vérifiez sa page. Les drapeaux de l’ONU et des Jeux olympiques font l’objet de restrictions d’usage.
- Ace Combat (partie de `strangereal.json`) : Ace Combat Wiki (wiki.gg) ; illustrations du jeu de Bandai Namco.
- TNO (`flags/tno.json`) : The New Order Wiki (wiki.gg) et Wikimedia Commons ; illustrations des créateurs du mod The New Order: Last Days of Europe.
