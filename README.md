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

## Langues (FR · EN · ES · DE)
- **Langue de l'interface** (Paramètres, ou FR/EN/ES/DE en haut à droite de l'accueil) : la régie, pour le professeur.
- **Langue de chaque aventure** (Atelier → « Langue de l'aventure ») : tout ce que voient les élèves (projection, « Vous êtes ici », animations, événements, monnaie, rangs, barre de pilotage, diplômes). Exemple : régie en français, aventure projetée en anglais.
- **8 aventures modèles entièrement rédigées dans les 4 langues** (récits, consignes, boutique) : Aventures → « Pack des 8 aventures modèles » → choisir la langue → Ajouter.
- Noms d'équipe laissés vides : ils s'adaptent à la langue de l'aventure (Équipe 1, Team 1, Equipo 1…).
- Option : une version traduite de la maquette d'accueil se dépose sous `assets/l6-accueil-en.webp`, `-es.webp` ou `-de.webp` ; sans fichier, l'accueil garde la maquette française.

## Utilisation en classe
- **Vidéoprojecteur en clone ou TBI** : cliquez sur « Plein écran » et pilotez tout depuis la projection, sans jamais montrer la régie aux élèves :
  - bougez la souris (ou touchez le haut de l'écran) : une barre apparaît en haut avec les passages, le sablier, les événements et le tirage au sort, puis se cache seule (📌 pour la garder) ;
  - cliquez sur une équipe en bas de l'écran pour la valider (ou valider ses élèves) et lui donner des pièces ;
  - raccourcis : `1`…`9` valider l'équipe n°, `Entrée` ouvrir le passage, `Maj+Entrée` forcer, `←` annuler, `T` sablier 3 min, `Espace` pause, `+` une minute, `B` bravo, `D` tirage au sort, `H` garder la barre, `X` carte du destin, `C` défi éclair, `Q` quête secondaire, `M` musique, `?` aide, `Échap` revenir à la régie.
- **Deux écrans en mode étendu** :
  - **Projeter** : ouvre une 2ᵉ fenêtre synchronisée à glisser sur le vidéoprojecteur (touche F = plein écran). Cliquez une fois sur « Activer le son ».
- Les récompenses d'une étape vont aux équipes qui l'ont validée au moment du passage. « Annuler » revient en arrière et retire ces récompenses.

## Pendant l'activité (v3.6)
- **Univers neutre « Classic Quest »** : carte sobre sans thème, pièces « Points », aventure « Ma séance » à remplir (bouton « Neutre » sur l'accueil).
- **Cartes du destin** : paquet propre à chaque univers, modifiable dans l'atelier (texte, cible, pièces). Tirage au bouton, touche `X`, ou automatique à mi-temps du sablier (Paramètres).
- **Défi éclair** (60 s) et **quêtes secondaires** individuelles : +10 ⭐ pour l'élève, +5 XP pour l'équipe, classement « Héros du jour » dans Trésors.
- **Système des cœurs** : 3 cœurs par équipe, −/+ (la fée 🧚 donne un cœur en plus), 💀 en dessous de zéro. « Bilan des cœurs » convertit : 3 = 5 pts, 2 = 3, 1 = 1, 0 = 0, −1 par crâne, puis remet 3 cœurs. Désactivable dans Paramètres.
- **Malédictions** (💀) : raisons prêtes à l'emploi, l'équipe perd un cœur (ou 2 pièces si les cœurs sont désactivés).
- **Coffre collectif** : toutes les pièces gagnées le remplissent ; paliers (100, 250, 500, 800) modifiables dans Trésors, remise à zéro possible.
- **Boutique** en deux rayons : pouvoirs du jeu et **récompenses en classe** (choisir sa place, joker devoir, DJ de la classe…).
- **Boss final** : étape avec barre de vie (12 PV par défaut), un coup par bonne réponse (+1 pièce), touches `1`…`9` en projection. Le passage reste fermé tant que le boss n'est pas vaincu.
- **Mot de passe** : l'étape s'ouvre quand la classe trouve le mot (accents, majuscules et ponctuation ignorés) ; cases vides en projection.
- **Useful language / phrases utiles** par étape, affichées en projection.
- **QR code** automatique en projection quand l'étape a un lien de document (bibliothèque qrcode-generator, MIT, intégrée).
- **Musique d'ambiance** générée en Web Audio, différente pour chaque univers (bouton ♪ ou `M`).

## Clés, portes et coffres (v3.7)
- **Clés** : chaque équipe a son trousseau 🗝️. On en gagne en validant une étape « qui donne une clé », dans un coffre, en l'achetant à la boutique (20 pièces) ou avec le bouton « Donner une clé ».
- **Portes verrouillées** : une étape peut demander 1 à 6 clés. Le passage reste fermé tant que les équipes n'ont pas utilisé assez de clés (plusieurs équipes peuvent coopérer). Dans les aventures modèles, « La galerie » (route secrète du carrefour) demande 2 clés et cache un coffre ; la 1re étape donne une clé à chaque équipe qui la valide.
- **Coffres** : bouton « Ouvrir un coffre » (ou coffre caché dans une étape). L'équipe tire au hasard une clé, des pièces ou un objet. Les objets vont dans son inventaire et s'utilisent en classe (« Utiliser » projette l'effet). Contenu et chances réglables dans Trésors → Contenu des coffres.
- **Pouvoir bonus** : choisir l'équipe puis le pouvoir offert (ou au hasard).
- **Bouclier** : si l'équipe en possède un, la fenêtre de malédiction propose de l'utiliser pour l'annuler.
- En projection, cliquez sur une équipe : ± clé, ouvrir un coffre, utiliser une clé sur la porte.

## Technique
- Un seul `index.html`, JavaScript **ES5** (pas de flèches, de gabarits ni de `?.`), données des univers et des modèles dans des blocs `<script type="application/json">`.
- Aucune `alert()`, `confirm()` ni `prompt()` : modales maison (compatibles iOS).
- Sauvegarde : clé `classquest-v3`. Les classes et aventures de la version précédente (`classquest-v2`) sont récupérées automatiquement au premier lancement.
- Diplômes : Trésors → Diplômes, puis dans la fenêtre d'impression choisir « Paysage » et cocher « Graphiques d'arrière-plan » si l'illustration n'apparaît pas.
- La sauvegarde complète (Paramètres → Exporter tout) se **réimporte**, tout comme les scénarios exportés.
- Sons générés en Web Audio : aucun fichier audio.
