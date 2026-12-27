# Design system, La Parenthèse Bel-Air

> ## ⚠️ UNE SEULE COULEUR DE CE DOSSIER EST PÉRIMÉE, DEPUIS LE 27 DÉCEMBRE 2026
>
> Le logo de la marque a été remis le 27 décembre 2026.
>
> **Le vert profond `#495A58` est remplacé par le vert chêne `#1B3A26`**, celui du logo. `#495A58` n'était pas un choix de marque, c'était la valeur `darkAccent` livrée par le thème Squarespace.
>
> **Tout le reste de ce dossier reste en vigueur :** le terracotta `#D4967D` et `#995033`, la décision du 13 décembre sur le bouton principal, la typographie, l'échelle et les espacements. La proposition de retirer le terracotta, faite le 27 décembre au matin, a été écartée par Philippe le jour même.
>
> **Référence en vigueur : `livrables/sites-web/2026-12-27_identite-marque/`**, qui ajoute le logo, le vert chêne, la règle du bronze et un thème sombre.


**Source :** extrait du site live `www.laparenthese-provence.com` le 13 décembre 2026.
**Méthode :** lecture publique des feuilles de style Squarespace (`site.css`, `static.css`), conversion HSL vers hex, calcul des contrastes WCAG 2.1.
**Rien n'a été modifié sur le site.**

---

## 1. Ce qui existe déjà, et qui est bon

Le site a une vraie identité, cohérente avec le positionnement éco-luxe. Elle n'était simplement documentée nulle part. La voici.

### Palette relevée

| Rôle Squarespace | Nom | Hex | HSL |
|---|---|---|---|
| `lightAccent` | Sable | `#E5E3DC` | 46.67, 14.75%, 88.04% |
| `black` | Encre | `#303636` | 180, 5.88%, 20% |
| `darkAccent` | Vert profond | `#495A58` | 172.94, 10.43%, 31.96% |
| `accent` | Terracotta | `#D4967D` | 17.24, 50.29%, 66.08% |
| `white` | Blanc | `#FFFFFF` | 0, 0%, 100% |

Sable + encre + vert profond + terracotta, c'est exactement le registre attendu : minéral, végétal, chaleur. Le vert profond est très légèrement cyané (teinte 173), ce qui l'éloigne du vert sapin banal. L'encre n'est pas un noir, c'est un gris-vert très sombre à 20 % de luminosité, cohérent avec le reste. Ces choix sont bons, on les garde.

### Typographie relevée

- **Titres :** Marcellus, graisse 400, interlignage 1.2em, approche -.02em, pas de capitales forcées
- **Corps et méta :** PT Serif, graisse 400, interlignage 1.5em, approche 0
- **Base :** 16px

Échelle, en multiplicateurs de la base :

| Niveau | Multiplicateur | Calcul | Mesuré en desktop |
|---|---|---|---|
| H1 | 4 | 64px | ~80,8px |
| H2 | 2,8 | 44,8px | ~57,5px |
| H3 | 2,2 | 35,2px | |
| H4 | 1,6 | 25,6px | |
| Texte grand | 1,4 | 22,4px | |
| Texte normal | 1 | 16px | 16px |
| Texte petit | 0,9 | 14,4px | |

L'écart entre le calcul et le mesuré vient du facteur fluide que Squarespace applique selon la largeur de fenêtre (environ 1,26 en desktop large). **Les multiplicateurs font foi**, pas les pixels.

Marcellus en titre et PT Serif en corps, deux serifs, est un choix défendable : Marcellus est une capitale romaine, PT Serif une transitionnelle robuste, elles ne se concurrencent pas. On garde.

### Composants et géométrie

- **Bouton principal :** fond `#D4967D`, texte blanc, rayon 300px (pilule), pas d'ombre
- **Rayon du site :** 0, angles vifs
- **Unité d'espacement :** 4px

---

## 2. Ce qui casse, et qu'il faut corriger

Trois problèmes, tous sur la même couleur. Le terracotta `#D4967D` est utilisé comme couleur de texte et de bouton alors que sa luminosité à 66 % ne le permet pas.

| Combinaison en place | Contraste | Seuil requis | Verdict |
|---|---|---|---|
| Texte blanc sur bouton terracotta | **2,48:1** | 4,5:1 | **Échec** |
| Lien terracotta sur blanc | **2,48:1** | 4,5:1 | **Échec** |
| Terracotta sur sable | **1,93:1** | 3:1 même en décoratif | **Échec** |

**Ce que ça veut dire concrètement :** le libellé de tes boutons « Réserver » est à la limite du lisible, en plein soleil sur un téléphone il disparaît. C'est le bouton qui porte l'objectif des 20 à 30 % de direct.

Le reste de la palette est sain :

| Combinaison | Contraste | Verdict |
|---|---|---|
| Encre sur blanc | 12,31:1 | Conforme |
| Encre sur sable | 9,58:1 | Conforme |
| Blanc sur vert profond | 7,27:1 | Conforme |
| Vert profond sur sable | 5,66:1 | Conforme |
| Encre sur bouton terracotta | 4,96:1 | Conforme |

### La correction

On ne change pas la teinte, on la décline. Même teinte (17,24), même saturation (50,29 %), luminosité abaissée :

- **`--terracotta` `#D4967D`** devient **strictement décoratif** : aplats larges, illustrations, séparateurs sur blanc. Jamais de texte dessus en blanc, jamais de texte dedans.
- **`--terracotta-profond` `#995033`** (luminosité 40 %) prend tous les rôles de texte : liens, libellés, fonds de boutons avec texte blanc. 5,92:1 sur blanc, 4,61:1 sur sable, conforme sur les deux fonds.
- **`--terracotta-survol` `#7B4029`** (luminosité 32 %) pour survol et focus.

**Décision du 13 décembre 2026 : option 2.**

Le bouton principal passe en **fond `#995033`, libellé blanc**, soit 5,92:1. Il devient plus affirmé et tranche mieux sur le sable, ce qui sert le positionnement éco-luxe et la lisibilité du CTA.

L'option écartée, pour mémoire : garder le fond `#D4967D` en passant le libellé en encre `#303636` (4,96:1), changement plus discret mais bouton moins présent.

### Application sur Squarespace

À faire côté Philippe, en plein écran, l'éditeur ne répondant pas correctement dans le volet navigateur de Claude.

1. **Conception**, puis **Couleurs**, puis le thème utilisé sur les pages concernées
2. Remplacer la valeur de l'**accent** `#D4967D` par **`#995033`**
3. Vérifier que le libellé des boutons est bien resté **blanc**
4. Contrôler les pages où le terracotta servait d'aplat décoratif : si un aplat vire au brun trop sombre, le repasser manuellement à `#D4967D`, qui reste la couleur décorative du système

**Point de vigilance :** sur Squarespace, l'accent du thème sert à la fois les boutons et les liens. Le changement corrige donc les deux échecs de contraste d'un coup, mais il assombrit aussi tout élément décoratif qui utilisait cette même valeur. D'où le contrôle à l'étape 4.

---

## 3. Les manques du système

Trois trous relevés, par ordre d'importance.

**Favicon par défaut Squarespace.** Le site sert `assets.squarespace.com/universal/default-favicon.ico`. Un onglet sans icône de marque, sur un positionnement éco-luxe, c'est une incohérence gratuite et gratuite à corriger.

**Aucune police utilitaire.** Marcellus et PT Serif ne couvrent pas les tableaux de prix, les grilles tarifaires et les devis, où il faut des chiffres alignés en colonnes. Recommandation : **Alegreya Sans**, humaniste, chaleureuse, conçue pour accompagner un serif de texte, disponible sur Google Fonts. À réserver aux données et aux libellés, jamais au texte courant.

**Aucune couleur sémantique.** Rien pour dire « disponible » ou « complet » dans un calendrier, « validé » ou « en attente » dans un devis. Ajoutées dans `tokens.css`, choisies pour ne pas se confondre avec le terracotta : `--valide #3D6B52`, `--alerte #A32E2E`.

---

## 4. Règles d'usage

1. **Le terracotta clair ne porte jamais de texte.** C'est la règle qui règle les trois échecs de contraste.
2. **Angles vifs partout, pilule pour les boutons seulement.** Le rayon 0 du site est une position, pas un oubli. Ne pas arrondir les cartes et les images.
3. **Deux serifs, pas trois polices de texte.** Marcellus aux titres, PT Serif au corps. Alegreya Sans ne sort que pour les chiffres et les libellés.
4. **Largeur de lecture 65 caractères.** Le livret et les devis se lisent sur téléphone, une ligne pleine largeur est illisible.
5. **Le vert profond est la couleur de structure,** pas un second accent. Fonds de section, pieds de page, filets. Un seul accent chaud, le terracotta.
