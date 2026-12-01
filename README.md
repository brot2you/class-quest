# Class Quest — by BROT2YOU

Transformez vos séances en aventures : carte d'étapes à débloquer, validation des élèves, des équipes ou de la classe, butin, boutique de pouvoirs, sablier, projection et diplômes.
Gratuit, sans compte, sans serveur. Les données restent dans le navigateur (localStorage).

## Mise en ligne (GitHub Pages)
1. Remplacez le contenu du dépôt par ce dossier : `index.html`, `assets/`, `.nojekyll`.
2. Supprimez l'ancien `Class-Quest-Refonte-index.html` (6 Mo d'images en base64, inutile désormais).
3. Settings → Pages → branche `main`, dossier racine.

## Ce qu'il y a dans `assets/`
| Dossier / fichier | Rôle |
|---|---|
| `l6-accueil.webp` | Votre maquette : c'est **le vrai écran d'accueil cliquable** (boutons, 8 hexagones d'univers, hibou = aide, coffre = trésors, carte = aventures) |
| `l2-embleme.webp`, `l3-icone.webp`, `l5-chibi.webp` | Logo de la barre, icône d'onglet, page Paramètres |
| `badges/` | Vos 24 icônes, **détourées** (fond transparent) : médaillons de la carte, onglets, boutons, événements |
| `univers/u0…u7.webp` | Les 8 hexagones d'univers découpés dans la maquette |
| `portails/u0…u7.webp` | Les 8 portails découpés dans la bannière L4 (cartes d'aventures, fond de projection) |
| `cartes/` | Vos 8 cartes d'univers |
| `hibou/` | Le hibou mascotte, 6 poses détourées |
| `blasons/` | Les 18 blasons d'équipe (dragon, aigle, lion… dino) |
| `monnaies/u0…u7.webp` | La monnaie de chaque univers |
| `badges/x-*.webp` | Badges en plus : chut, éclair, clé, dé, bouclier, potion |
| `diplome.webp` | Fond du diplôme imprimable (A4 paysage) |
| `fond.webp` | Fond flouté des pages intérieures |
| `icons/`, `l1`, `l4` | Vos originaux, conservés |

### Cartes illustrées et hibou
- `cartes/u0…u7.webp` : vos 8 cartes (0 Donjon, 1 Pirates, 2 Espace, 3 Mystère, 4 Magie, 5 Civilisations, 6 Océan, 7 Temps). Les étapes des aventures modèles sont posées sur leurs clairières. Pour changer une carte, remplacez le fichier (paysage 16:9, même nom).
- `hibou/` : les 6 poses détourées (salut, bravo, chut, temps, indice, dodo), utilisées dans l'aide, le lancement, les événements, le sablier, l'annulation et la fin d'aventure.
- Un décor propre à une seule aventure peut aussi être importé depuis l'Atelier (1,5 Mo max, stocké dans le navigateur).

## Utilisation en classe
- **Projeter** : ouvre une 2ᵉ fenêtre synchronisée à glisser sur le vidéoprojecteur (touche F = plein écran). Cliquez une fois sur « Activer le son ».
- **Plein écran** : projette sur l'écran actuel (Échap pour revenir).
- Les récompenses d'une étape vont aux équipes qui l'ont validée au moment du passage. « Annuler » revient en arrière et retire ces récompenses.

## Technique
- Un seul `index.html`, JavaScript **ES5** (pas de flèches, de gabarits ni de `?.`), données des univers et des modèles dans des blocs `<script type="application/json">`.
- Aucune `alert()`, `confirm()` ni `prompt()` : modales maison (compatibles iOS).
- Sauvegarde : clé `classquest-v3`. Les classes et aventures de la version précédente (`classquest-v2`) sont récupérées automatiquement au premier lancement.
- Diplômes : Trésors → Diplômes, puis dans la fenêtre d'impression choisir « Paysage » et cocher « Graphiques d'arrière-plan » si l'illustration n'apparaît pas.
- La sauvegarde complète (Paramètres → Exporter tout) se **réimporte**, tout comme les scénarios exportés.
- Sons générés en Web Audio : aucun fichier audio.
