# Fonétik

Trouver des mots par leurs sons, pour préparer des séances d'orthophonie.

**Utiliser l'appli : https://thierrybars.github.io/Fonetik/**

Rien à installer : l'appli tourne dans le navigateur. Le dictionnaire (environ 8 Mo) se charge à la première ouverture.

## Ce qu'elle fait

- **Recherche par sons** : sons à contenir ou à exclure, tous n'importe où, dans un ordre donné, en groupe collé ou selon un motif. On peut aussi partir d'un mot (« Prendre ses sons ») ou taper les anciens codes phonétiques (ex. `afiGist`).
- **Position du son** dans le mot (début, milieu, fin) et dans la syllabe (attaque, coda), longueur minimale et maximale.
- **Paires minimales** et mots aux mêmes sons.
- **Filtres** : fréquence (2 000, 10 000 ou 50 000 mots les plus courants), niveau scolaire (manuels de CP, CE1, CE2–CM2), catégorie grammaticale, mots de base seulement (sans formes conjuguées ni accordées), sigles et expressions.
- **Tri** : les plus courants d'abord, alphabétique, par longueur.
- **Panier de séance** : on garde des mots au fil de plusieurs recherches, puis on les copie (avec ou sans phonétique), on les télécharge en .txt, ou on les imprime en liste, en loto (4 planches) ou en cartes à découper.

## Fichiers

- `index.html` : l'appli.
- `lexique.json` : données tirées de Lexique.
- `manulex.json` : niveaux scolaires tirés de Manulex.

## Sources et licences des données

- **Lexique 4.15** : Boris New, Christophe Pallier et al., [lexique.org](http://www.lexique.org). Licence [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). Transcriptions phonétiques, fréquences, catégories, lemmes et découpage syllabique. `lexique.json` est une adaptation de Lexique et reste sous la même licence.
- **Manulex** : Bernard Lété, Liliane Sprenger-Charolles et Pascale Colé (2004), *MANULEX: A grade-level lexical database from French elementary school readers*, Behavior Research Methods, Instruments, & Computers, 36(1), 156-166. Licence [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/deed.fr) : usage non commercial. `manulex.json` est une adaptation de Manulex et reste sous la même licence.

## Autres crédits

- **Polices** : [Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible) (Braille Institute) et [Charis SIL](https://software.sil.org/charis/) (SIL International), chargées depuis Google Fonts, sous licence SIL Open Font License.
- **Développement** : Thierry, avec l'aide de Claude (Anthropic).
