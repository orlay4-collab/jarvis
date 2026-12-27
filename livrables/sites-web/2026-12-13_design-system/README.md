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


Projet du 13 décembre 2026.

## Ce que contient ce dossier

| Fichier | Contenu |
|---|---|
| `design-system.md` | Le système documenté : palette, typographie, audit de contraste, règles d'usage |
| `tokens.css` | Les variables CSS prêtes à réutiliser dans les livrables HTML |
| `apercu.html` | Page de référence visuelle, nuanciers et spécimens. Publiée en artifact |

## D'où ça vient

Extrait du site live `www.laparenthese-provence.com` le 13 décembre 2026, par lecture publique des feuilles de style Squarespace. Aucune modification n'a été faite sur le site, et aucune ne peut l'être depuis ce dossier.

Le workspace ne contenait **aucun** design system avant ce travail : `livrables/sites-web/` était vide, `CONTEXT.md` ne documentait ni palette ni police, et le seul CSS existant était celui de la fiche de relevé du mur Viroc, une palette bricolée pour l'occasion et sans rapport avec la marque.

## Décisions prises

1. **L'identité du site est conservée.** Sable, encre, vert profond, terracotta, Marcellus et PT Serif : c'est cohérent avec le positionnement éco-luxe, il n'y avait pas lieu de repartir de zéro.
2. **Le terracotta clair est reclassé en couleur décorative.** À 2,48:1 sur blanc il ne peut pas porter de texte. Une variante profonde `#995033` reprend tous les rôles de texte et de bouton.
3. **Alegreya Sans est ajoutée comme police utilitaire,** pour les chiffres des grilles tarifaires et des devis. Marcellus et PT Serif ne savent pas faire ça.
4. **Bouton principal, option 2 retenue le 13 décembre 2026 :** fond `#995033`, libellé blanc, 5,92:1. Cible d'application : le site perso Squarespace. Mode opératoire dans `design-system.md`, section 2.

## Ce qui reste à faire

**Le favicon.** Le site sert encore l'icône par défaut Squarespace.

## Application sur Squarespace

**Les tokens de ce dossier ne s'appliquent pas tout seuls.** Pour le site, la correction passe par l'éditeur Squarespace, Conception puis Couleurs, en modifiant la valeur de l'accent du thème. D'après `CONTEXT.md`, les panneaux de réglage de page ne répondent pas aux clics dans le volet navigateur étroit de Claude : **cette manipulation se fait côté Philippe, en plein écran.**

`tokens.css` sert, lui, directement et sans intermédiaire aux livrables HTML produits ici : livret d'accueil, devis, fiches.
