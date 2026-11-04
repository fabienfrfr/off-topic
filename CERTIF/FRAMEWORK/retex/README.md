# RETEX Mission IA (Typst)

Une seule source, trois versions (le contenu des slides est identique) :

| Version | Commande | Contenu |
| --- | --- | --- |
| externe (défaut) | `make externe` ou `typst compile retex.typ RETEX_IA_externe.pdf` | aucun logo, sans couverture ni sommaire |
| interne | `make interne` ou `typst compile --input version=interne retex.typ RETEX_IA_interne.pdf` | un seul logo, avec couverture et sommaire |
| full | `make full` ou `typst compile --input version=full retex.typ RETEX_IA_full.pdf` | tous les logos, avec couverture et sommaire |

`make` (ou `make all`) génère l'externe, puis l'interne et le full si les fichiers privés sont présents.

## Fichiers
- `retex.typ` : le contenu des slides (versionné).
- `terms.typ` : termes anonymisés, communs à toutes les versions (versionné).
- `config_externe.typ` : options de la version externe (aucun logo, pas de pages 1 et 2) (versionné).
- `refs.bib` : références BibTeX ; chaque slide cite ses sources avec un lien cliquable (liste complète en annexe).
- **Fichiers privés, ignorés par git** (voir `.gitignore`) : `config_interne.typ`, `config_full.typ` (logos), `front.typ` (couverture et sommaire) et le dossier `assets/` (logos et images).

La version externe ne référence aucun de ces fichiers privés : un clone du dépôt sans eux compile sans erreur.

## Prérequis
Typst >= 0.13 ; aucune extension. Polices : Arial / Arial Black (repli Liberation / DejaVu si absentes).
