# Marche à suivre

**L'ordre compte.** L'étape 1 doit être terminée avant l'étape 4. Si `context/` est commité alors que le dépôt est encore public, les données sont publiées, et les retirer de l'historique Git est une opération pénible qui ne garantit rien, puisque GitHub conserve des copies des commits un certain temps.

---

## Étape 1. Passer le dépôt en privé

À faire dans le navigateur, sur GitHub. Deux minutes.

1. Ouvrir **https://github.com/orlay4-collab/jarvis/settings**
2. Descendre tout en bas de la page, jusqu'à l'encadré rouge **Danger Zone**
3. Sur la ligne **Change repository visibility**, cliquer **Change visibility**
4. Choisir **Make private**
5. GitHub demande de confirmer en recopiant `orlay4-collab/jarvis`. Le recopier, puis valider

Les libellés de GitHub bougent au fil des mises à jour. Si les mots exacts diffèrent, le repère fiable reste l'encadré rouge en bas de la page des réglages.

**Ce que ça ne casse pas :** les sessions cloud de Claude Code continuent de fonctionner. L'application GitHub de Claude garde son accès, la visibilité n'y change rien.

**Vérification :** recharger la page du dépôt. Un badge `Private` doit apparaître à côté du nom.

---

## Étape 2. Récupérer la nouvelle configuration sur la machine

Dans le terminal, à la racine du workspace.

Le `.gitignore` révisé a été commité depuis une session cloud, sur la branche
de travail `claude/gallant-ritchie-55jopt`, pas sur `main`. Un simple
`git pull` ne le ramène donc pas, il faut fusionner cette branche.

```bash
cd ~/jarvis    # adapter au chemin réel du workspace
git fetch origin
git merge origin/claude/gallant-ritchie-55jopt
```

Vérifier que c'est bien arrivé :

```bash
tail -15 .gitignore
```

Les dernières lignes doivent mentionner `context/prive/` et non plus
`context/` seul.

---

## Étape 3. Trier le contenu de `context/`

Créer le dossier privé, puis y déplacer ce qui ne doit jamais partir sur Git.

```bash
mkdir -p context/prive
```

**Va dans `context/prive/` :**

- les codes d'accès, boîtier à clés, Wi-Fi, alarme, portail
- les identifiants et mots de passe des plateformes, Airbnb, Booking, Vrbo, GreenGo, Smoobu, Beyond, Stripe
- les relevés bancaires, le RIB, les documents comptables nominatifs
- toute donnée voyageur nominative, noms, adresses mail, téléphones, pièces d'identité, registre de taxe de séjour

Ce dernier point n'est pas qu'une question de prudence. Les données de tes voyageurs sont des données personnelles au sens du RGPD, et un historique Git est un endroit dont on ne les efface pas.

**Reste dans `context/CONTEXT.md` :**

- le profil, les objectifs, le positionnement, la concurrence
- les chiffres agrégés, chiffre d'affaires, ADR, taux d'occupation, charges, marges
- les synthèses d'analyses, sans identifiant ni lien de connexion

Si un fichier mélange les deux, le couper en deux plutôt que de le classer en entier du mauvais côté.

---

## Étape 4. Vérifier avant de commiter

```bash
git status --short
```

Lire la liste ligne par ligne. Doivent apparaître `context/CONTEXT.md`, `context/HISTORY.md`, et les fichiers de `context/import/analyses/`. **Ne doit apparaître ni `.env`, ni quoi que ce soit sous `context/prive/`.**

Pour tester un fichier précis :

```bash
git check-ignore -v context/prive/codes.md
```

Une ligne de réponse signifie que le fichier est bien ignoré. Aucune réponse signifie qu'il partirait sur Git.

---

## Étape 5. Commiter

Lancer `/commit` dans Claude Code, qui fait l'état des lieux et vérifie qu'aucun secret ne part, ou bien à la main :

```bash
git add .gitignore context/ livrables/
git commit -m "Verse le contexte au dépôt et isole les données sensibles dans context/prive/"
git push
```

---

## Étape 6. Contrôler que ça marche

Ouvrir une **nouvelle** session cloud sur claude.ai/code et lancer `/prime`.

Le résumé doit citer des éléments qui ne figurent que dans `CONTEXT.md`, des chiffres par exemple, et non plus seulement ceux de `CLAUDE.md`. Si c'est le cas, l'opération est réussie.

---

## Règle à tenir ensuite

À chaque fois qu'une analyse produit un chiffre ou un constat durable, il va dans `CONTEXT.md` ou dans `context/import/analyses/`, pas seulement dans un livrable. C'est ce qui garantit qu'une session cloud repart avec le bon contexte sans rien avoir à recoller à la main.
