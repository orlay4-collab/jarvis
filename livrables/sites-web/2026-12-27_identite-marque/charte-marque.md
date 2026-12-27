# Charte de marque, La Parenthèse Bel-Air

**Version 2, 27 décembre 2026.** Complète le design system du 13 décembre 2026 (`livrables/sites-web/2026-12-13_design-system/`), qui reste la référence pour la typographie, l'échelle et les espacements.

**Ce document fait foi.** Tout livrable produit ici, toute page, tout devis, tout visuel s'y conforme sans qu'il soit besoin de le redemander.

---

## 0. Ce sur quoi cette charte est construite, et ce qui manque

| Élément | État |
|---|---|
| Logo | Fourni le 27 décembre 2026, en **maquette PNG** (1380 x 752 px), rendu letterpress sur papier texturé |
| Fichier vectoriel du logo | **Manquant.** Pas de SVG, pas d'AI, pas d'EPS |
| Document de charte | **Manquant.** Aucun document de référence n'accompagnait le logo |
| Couleurs du logo | **Reconstituées par mesure**, voir méthode ci-dessous |
| Couleurs du site | Relevées sur les feuilles de style Squarespace le 13 décembre 2026 |
| Typographie du logo | **Non confirmée.** Identification visuelle seulement |

**Dit franchement :** il n'y avait pas de charte à configurer, il y avait un logo à partir duquel en écrire une. Les valeurs du logo ci-dessous sont des reconstitutions honnêtes, pas des valeurs officielles sorties d'un fichier source.

### Méthode de relevé des couleurs du logo

La maquette est un rendu d'impression en relief : chaque trait porte une ombre portée et un bord éclairé, donc aucun pixel ne donne l'encre exacte. Procédé retenu, sur le million de pixels de l'image :

1. Décodage complet du PNG, hors de toute bibliothèque d'image, pour lire les valeurs brutes.
2. Classement des pixels par teinte, en écartant le fond (luminosité > 80 %) et les gris d'ombre (saturation < 15 %).
3. Pour chaque famille, lecture de la **médiane de la bande 70 à 85 % de luminosité**, c'est à dire le plein du trait, ni l'ombre creusée ni le bord surexposé.

Résultat brut : vert `#213D2B`, bronze `#856A3D` au plein du trait et `#9C804F` sur la partie éclairée.

---

## 1. Le logo

### Ce qu'il montre

Une maison en trait simple, de face, cheminée à droite et toit hachuré, posée sur une ligne de sol. Autour, un arc ouvert en deux branches : une branche feuillue verte qui monte à gauche, une branche dorée qui redescend à droite. Dessous, en capitales serif, **LA PARENTHÈSE**, et en dessous, en bronze, **(Éco-Luxe)** entre parenthèses.

### Pourquoi il fonctionne

L'arc en deux branches **fait littéralement une parenthèse autour de la maison.** Le nom n'est pas illustré, il est construit. C'est rare et c'est l'atout principal de ce logo : il dit le positionnement sans avoir à l'écrire. Les chênes centenaires, qui sont l'argument de vente du lieu, sont dans la branche feuillue. Le mot « Éco-Luxe » est lui-même entre parenthèses, ce qui prolonge l'idée au lieu de la répéter.

### Règles d'emploi

| Règle | Valeur |
|---|---|
| Zone de protection | Égale à la hauteur des capitales de LA PARENTHÈSE, sur les quatre côtés. Rien n'entre dedans |
| Taille minimale, écran | 180 px de large. En dessous, « (Éco-Luxe) » devient illisible |
| Taille minimale, impression | 40 mm de large |
| Fond autorisé | Crème, sable, blanc. Sur photo, uniquement sur une zone calme et claire |
| Fond interdit | Toute photo chargée, tout aplat vert, bronze ou terracotta, tout fond sombre tant qu'il n'existe pas de version monochrome claire |

### Interdits

1. Ne pas redessiner, retracer ou « nettoyer » le logo à partir du PNG. Le résultat ne serait pas le logo.
2. Ne pas changer les couleurs du logo, ni le passer en monochrome improvisé.
3. Ne pas séparer la maison de l'arc, ni l'emblème du nom, tant qu'aucune version courte n'a été dessinée.
4. Ne pas étirer, incliner, ajouter d'ombre portée, de contour ou de dégradé.
5. Ne pas utiliser la maquette letterpress comme logo. Le papier, le grain et le relief font partie du décor de la maquette, pas de la marque.

### Ce qu'il faut obtenir, par ordre d'urgence

1. **Le fichier vectoriel** (SVG ou AI). Sans lui, pas d'impression propre, pas de signalétique, pas de grand format, pas de favicon net. C'est le point bloquant.
2. **Une version horizontale**, emblème à gauche et nom à droite, pour les en-têtes de site et de documents.
3. **Une version emblème seul**, la maison et l'arc sans le nom, pour l'avatar Instagram, le favicon et le tampon.
4. **Une version monochrome**, vert chêne uniquement puis blanc, pour la gravure, le marquage à chaud et les fonds sombres.

---

## 2. Les couleurs

La marque tient sur deux sources : le logo, et le site qui existait avant lui. Les deux sont conservées, chacune avec son territoire.

### Les couleurs du logo

| Nom | Hex | Rôle |
|---|---|---|
| **Vert chêne** | `#1B3A26` | Couleur principale. Titres, aplats, structure |
| Vert chêne clair | `#2E5940` | Survol, états actifs, aplats secondaires |
| **Bronze** | `#8A6D3B` | **Le logo, et rien d'autre** |
| Crème | `#F5F2EB` | Fond principal, le papier du logo |

Le vert mesuré sur la maquette donnait `#213D2B`. La valeur retenue, `#1B3A26`, est très légèrement plus sombre et plus saturée : elle compense l'éclaircissement du rendu papier et gagne en profondeur à l'écran. L'écart est invisible à l'œil, il se voit seulement au contraste.

### Les couleurs du site, conservées

| Nom | Hex | Rôle |
|---|---|---|
| **Terracotta** | `#D4967D` | Accent. **Décoratif strict**, voir règle 3 |
| **Terracotta profond** | `#995033` | Texte, liens, fond du bouton principal |
| Terracotta survol | `#7B4029` | Survol et focus |
| Sable | `#E5E3DC` | Fond secondaire |
| Encre | `#303636` | Texte courant long |

### Les quatre règles

1. **Le bronze ne sort pas du logo.** Il n'entre ni dans un bouton, ni dans un filet, ni dans un titre. C'est une couleur d'emblème, pas une couleur d'interface.

2. **Jamais de bronze et de terracotta au contact direct.** Toujours du crème, du sable ou du blanc entre les deux. Le motif est mesurable : le bronze est à teinte 38, saturation 40 %, luminosité 39 %, le terracotta profond à teinte 17, saturation 50 %, luminosité 40 %. **Même valeur, 21 degrés de teinte d'écart.** Côte à côte, ils ne tranchent pas, ils ont l'air d'une erreur d'impression. Séparés par un neutre, chacun tient son rôle. Sur le site c'est déjà le cas naturellement : le logo est en en-tête sur fond crème, les boutons sont plus bas dans la page.

3. **Le terracotta clair `#D4967D` ne porte jamais de texte.** 2,48:1 sur blanc, 2,22:1 sur crème, 1,93:1 sur sable. Il échoue partout. Aplats larges, illustrations, séparateurs : oui. Texte dedans ou texte dessus : jamais. Tout rôle de texte passe à `#995033`.

4. **Les titres sont en vert chêne, le bouton principal en terracotta profond.** Le vert structure, le terracotta appelle à l'action. Chacun son travail.

### Matrice de contrastes, WCAG 2.1

Toutes les valeurs ont été calculées, aucune n'est estimée.

| Couleur | Sur blanc | Sur crème | Sur sable |
|---|---|---|---|
| Vert chêne `#1B3A26` | 12,50 AAA | 11,18 AAA | 9,73 AAA |
| Vert chêne clair `#2E5940` | 8,02 AAA | 7,17 AAA | 6,24 AA |
| Terracotta `#D4967D` | 2,48 **échec** | 2,22 **échec** | 1,93 **échec** |
| Terracotta profond `#995033` | 5,92 AA | 5,29 AA | 4,61 AA |
| Terracotta survol `#7B4029` | 8,05 AAA | 7,20 AAA | 6,27 AA |
| Encre `#303636` | 12,31 AAA | 11,01 AAA | 9,58 AAA |
| Bronze `#8A6D3B` | 4,85 AA | 4,34 grand texte | 3,78 grand texte |

Texte blanc sur bouton terracotta profond : **5,92 AA.** Texte blanc sur aplat vert chêne : **12,50 AAA.**

### Le bouton principal

**Fond `#995033`, libellé blanc, 5,92:1.** C'est la décision du 13 décembre 2026, confirmée le 27 décembre après réexamen.

Elle corrige un défaut réel : le bouton d'origine, fond `#D4967D` avec libellé blanc, donnait 2,48:1. Le libellé « Réserver » disparaissait en plein soleil sur un téléphone, et c'est le bouton qui porte l'objectif des 20 à 30 % de réservations en direct.

### La seule couleur qui sort

**Le vert profond `#495A58` est remplacé par le vert chêne `#1B3A26`.**

Motif : `#495A58` est un gris cyané à 10 % de saturation, pas un vert. Ce n'était pas un choix de marque, c'était la valeur `darkAccent` livrée par le thème Squarespace. À côté du vert franc du logo, il paraît délavé. Le vert chêne, lui, vient du logo et passe AAA sur les trois fonds.

### Le thème sombre

Pour les livrables HTML qui le proposent. Fond vert très sombre `#14211A`, texte crème `#E8E4DA`, titres en vert clair `#A9CDB4`, accent terracotta `#D4967D` qui devient enfin lisible (6,70:1 sur le fond sombre, contre 2,22:1 sur crème), bouton en terracotta clair `#E0A98F` avec libellé sombre, 8,11:1.

---

## 3. La typographie

### Le logo

Le nom est composé en **capitales serif à empattements fins et contraste marqué**, de la famille des capitales romaines classiques. Cette lettre est **compatible avec Marcellus**, déjà en place sur le site, sans que le rendu permette de l'affirmer. À confirmer sur le fichier source.

**Si ce n'est pas Marcellus, c'est Marcellus qui devra s'aligner, pas l'inverse.** Le logo ne se recompose pas.

### Le système

Inchangé par rapport au 13 décembre 2026.

| Usage | Police |
|---|---|
| Titres | Marcellus, graisse 400, interlignage 1,2, approche -0,02em |
| Corps | PT Serif, graisse 400, interlignage 1,5 |
| Chiffres, tableaux, grilles tarifaires, devis | Alegreya Sans |

Échelle, en multiplicateurs d'une base de 16 px : H1 x4, H2 x2,8, H3 x2,2, H4 x1,6, grand x1,4, normal x1, petit x0,9.

### Le mot « Éco-Luxe »

Il s'écrit **entre parenthèses, avec un É capital accentué et un trait d'union**, exactement comme dans le logo. Dans le texte courant, en revanche, on écrit « éco-luxe » en minuscules, sans parenthèses. Les parenthèses appartiennent au logo, pas à la langue.

---

## 4. La voix

Relevée sur le site, elle est cohérente et on la garde.

| Règle | Détail |
|---|---|
| Adresse | **Vouvoiement**, toujours, voyageurs comme prospects |
| Registre | Sensoriel et concret : l'ombre des chênes, le chant des cigales, le silence. Jamais abstrait |
| Promesse | La parenthèse, la déconnexion, le temps suspendu. Pas la performance ni le gadget |
| Preuves | Chiffrées et vérifiables : literie 160x200, Wifi 7, 15 minutes d'Aix, plus de 20 % d'économie en direct |
| Interdits | Le superlatif creux, le point d'exclamation, l'emoji dans un texte de marque, le tiret long |
| Mascottes | Arlo le Bengal et Pépétte la poule font partie du récit du lieu, pas d'un argumentaire |

---

## 5. Applications

| Support | Version du logo | Fond | À faire |
|---|---|---|---|
| Site Squarespace, en-tête | Horizontale | Crème ou blanc | Attente du vectoriel |
| Favicon | **Déjà fait**, signe « deux parenthèses » du 13 décembre 2026 | Encre | **N'attend pas le vectoriel.** Reste à téléverser, `livrables/sites-web/2026-12-13_design-system/favicon/png/favicon-encre-512.png`. Voir la note ci-dessous |
| Instagram, avatar | Emblème seul | Crème | Attente du vectoriel |
| Cartes cadeaux | Complète | Crème | Vérifier le rendu à 90, 195 et 390 € |
| Devis, factures, livret d'accueil | Horizontale | Blanc | Produits ici, avec `tokens.css` |
| Signature de courriel | Horizontale, 180 px | Blanc | |
| Signalétique sur place | Monochrome vert chêne | Bois clair | Attente du vectoriel et de la version monochrome |

### Note sur le favicon

Un favicon a été créé le 13 décembre 2026, avant le logo : **deux parenthèses**, fond encre `#303636`, trait terracotta `#D4967D`, 4,96:1. Le site sert toujours l'icône Squarespace par défaut, il reste à le téléverser, dans Paramètres puis Apparence du navigateur.

**Bonne nouvelle : son signe colle au logo.** Le logo fait lui-même une parenthèse autour de la maison, donc le favicon dit la même chose, en plus court. Il n'y a pas lieu de le refaire, et il n'attend pas le fichier vectoriel.

**Une question reste ouverte :** ses couleurs sont celles d'avant le logo. Depuis que le vert chêne est la couleur principale, un fond `#1B3A26` avec un trait crème serait plus juste qu'un fond encre avec un trait terracotta. Le fond sombre, lui, reste un bon choix : la barre d'onglets des navigateurs est presque toujours claire. À arbitrer avec Philippe, ce n'est pas urgent.

---

## 6. Ce qui change, en une page

| | Avant, 13 décembre | Maintenant |
|---|---|---|
| Couleur principale | Vert profond `#495A58` | **Vert chêne `#1B3A26`**, celui du logo |
| Accent | Terracotta `#D4967D` / `#995033` | **Inchangé** |
| Bouton principal | Fond `#995033`, texte blanc | **Inchangé** |
| Fond principal | Sable `#E5E3DC` | **Crème `#F5F2EB`**, sable en secondaire |
| Le bronze du logo | N'existait pas | **Réservé au logo**, interdit en interface |
| Typographie | Marcellus, PT Serif, Alegreya Sans | Inchangée |

**Un seul remplacement sur le site :** le gris-vert devient le vert du logo. Le terracotta, qui est l'accent de la marque depuis le début, reste l'accent de la marque.

---

## Historique des décisions

| Date | Décision |
|---|---|
| 13 décembre 2026 | Bouton principal en fond `#995033`, libellé blanc, pour corriger un contraste de 2,48:1 |
| 27 décembre 2026, matin | Proposition de retirer le terracotta au profit du bronze du logo |
| **27 décembre 2026, décision de Philippe** | **Le terracotta reste l'accent de la marque.** Le bronze est confiné au logo, le vert chêne remplace le gris-vert, et le bouton du 13 décembre est confirmé |
