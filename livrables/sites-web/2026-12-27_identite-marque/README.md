# Identité de marque, La Parenthèse Bel-Air

Projet du 27 décembre 2026. Déclenché par la remise du logo.

## Ce que contient ce dossier

| Fichier | Contenu |
|---|---|
| `charte-marque.md` | La charte : logo, palette, typographie, voix, applications, règles d'usage |
| `tokens.css` | Les variables CSS, version 2, thème clair et thème sombre |
| `logo/logo-la-parenthese-maquette.png` | La maquette fournie. Copie de travail |

Le logo d'origine est rangé en entrée, dans `context/import/identite/`.

## Le système consultable

Le même contenu existe en système de marque navigable, avec les nuanciers en direct, les deux thèmes et le logo :

**https://claude.ai/artifact/6McxbRNDPEaSqEFWXPCWBr**

Il est privé. Personne n'y a accès tant que tu ne le partages pas.

C'est la version à ouvrir pour voir les couleurs. Les fichiers de ce dossier sont la version à lire et à réutiliser dans le code.

## La décision du 27 décembre

J'avais proposé de retirer le terracotta au profit du bronze du logo. **Philippe a tranché contre, et il a eu raison :** le motif était un jugement de cohérence, pas un défaut mesurable, et le terracotta est l'accent de la marque depuis le début.

La charte retenue :

1. **Le terracotta reste l'accent.** `#D4967D` en décoratif, `#995033` dès qu'il y a du texte.
2. **Le bronze du logo ne sort pas du logo.** Pas de bouton bronze, pas de filet bronze.
3. **Jamais de bronze et de terracotta au contact direct.** Toujours un neutre entre les deux. Motif chiffré : même luminosité à un point près, 21 degrés de teinte d'écart. Côte à côte, ils ont l'air d'une erreur d'impression plutôt que d'un choix.
4. **Le vert chêne `#1B3A26` remplace le gris-vert `#495A58`.** Seul remplacement sur le site. `#495A58` n'était pas un choix de marque, c'était la valeur livrée par le thème Squarespace.
5. **Le bouton principal reste `#995033` avec libellé blanc.** Décision du 13 décembre, confirmée.

## Ce qui a été fait

1. **Les couleurs du logo ont été mesurées**, pas devinées. Décodage du PNG pixel par pixel, classement par teinte, lecture du plein du trait en écartant les ombres du rendu letterpress. Méthode dans la charte, section 0.
2. **Tous les contrastes ont été calculés**, dans les deux thèmes. Aucune valeur de la charte n'est estimée.
3. **Un thème sombre complet** a été défini et vérifié. Le terracotta y devient enfin lisible : 6,70:1 sur fond sombre, contre 2,22:1 sur crème.

## Ce qui reste à faire, côté Philippe

### Bloquant

**Récupérer le fichier vectoriel du logo**, en SVG ou en AI, auprès de qui l'a créé. Sans lui :
- pas d'impression propre, le PNG se pixellise dès 40 mm
- pas de signalétique sur place
- pas d'avatar Instagram correct

Demander en même temps les trois déclinaisons : horizontale, emblème seul, monochrome.

### Une seule retouche sur le site

**Remplacer le vert profond `#495A58` par le vert chêne `#1B3A26`.** Squarespace, Conception puis Couleurs, valeur `darkAccent` du thème. L'accent terracotta ne bouge pas.

D'après `CONTEXT.md`, les panneaux de réglage de page ne répondent pas aux clics dans le volet navigateur étroit de Claude : **cette manipulation se fait de ton côté, en plein écran.**

### Quand le vectoriel sera là

| Support | Action |
|---|---|
| Favicon du site | **Rien à attendre.** Le favicon du 13 décembre est prêt, il reste à le téléverser |
| Avatar Instagram | Emblème seul sur fond crème |
| En-tête du site | Version horizontale |
| Cartes cadeaux | Vérifier le rendu sur les trois formules |

## Ce qui a été vérifié au passage

Le site n'est **pas** en `noindex` et son `robots.txt` ne bloque **aucun** robot d'IA, ni GPTBot, ni ClaudeBot, ni Google-Extended. La mention `noindex` que remontait l'outil de lecture venait du cadre de réservation Smoobu inséré dans la page, pas de la page elle-même. Rien à corriger.

## Rapport avec le design system du 13 décembre 2026

`livrables/sites-web/2026-12-13_design-system/` reste valable pour **la typographie, l'échelle, les espacements et tout le travail sur le terracotta**, qui ne changent pas.

Une seule de ses couleurs est périmée : le vert profond `#495A58`. Un bandeau le signale sur ses deux fichiers.

Son `tokens.css` reste en place pour que les livrables HTML déjà produits continuent de s'afficher. Le nouveau `tokens.css` conserve `--vert-profond` en alias, pointé vers le vert chêne.
