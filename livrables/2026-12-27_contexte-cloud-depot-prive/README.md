# Rendre le contexte disponible en session cloud

**Créé le 27 décembre 2026.** Répond à un constat fait au lancement de `/prime` ce jour-là : en session cloud, `context/CONTEXT.md` et `context/HISTORY.md` sont absents, donc Claude démarre sans contexte.

## Le problème

Les sessions cloud de Claude Code tournent sur un clone frais du dépôt GitHub. Tout ce qui n'est pas versionné n'existe pas pour elles. Or `.gitignore` excluait `context/` en bloc, pour une bonne raison : **le dépôt `orlay4-collab/jarvis` est public.**

Le `.gitignore` protégeait donc correctement les données, mais au prix du contexte. Le vrai problème n'était pas l'exclusion, c'était la visibilité du dépôt.

## État de l'exposition au 27 décembre 2026

| Mesure | Valeur |
|---|---|
| Dépôt créé le | 25 novembre 2026 |
| Forks | 0 |
| Étoiles | 0 |
| Observateurs | 0 |

Personne n'a copié le dépôt. Ce qui a été public pendant un mois reste potentiellement en cache chez des tiers, mais rien de critique n'y figurait : pas de mot de passe, pas de chiffre d'affaires, pas de donnée voyageur nominative. En revanche la stratégie d'exploitation y était en clair, lisible par un concurrent du bassin aixois.

## La décision

**Passer le dépôt en privé, puis versionner `context/`, en gardant hors de Git ce qui n'a rien à y faire même en privé.**

Écartées : stocker le contexte dans Google Drive ou Notion, et créer un second dépôt privé. Les deux obligent à démonter le câblage existant, où `/prime`, `/update` et `/commit` travaillent déjà sur des fichiers du dépôt, pour le remplacer par une dépendance à un connecteur. Cette session même a vu une trentaine de connecteurs échouer à se connecter, ce qui illustre le risque.

## Le nouveau partage

| Chemin | Sort | Pourquoi |
|---|---|---|
| `context/CONTEXT.md` | versionné | Ce dont Claude a besoin à chaque session |
| `context/HISTORY.md` | versionné | Continuité entre les sessions |
| `context/import/analyses/` | versionné | Beyond, Smoobu, GBP, SEO. C'est la matière de l'analyse tarifaire |
| `context/import/` (le reste) | **hors Git** | PDF, exports, captures. Volumineux, souvent sensibles, et déjà synthétisés dans les analyses |
| `context/prive/` | **hors Git** | Codes d'accès, identifiants, relevés, données voyageurs nominatives |
| `.env` | **hors Git** | Inchangé |

Un dépôt privé reste un dépôt, et un dépôt se clone. D'où le maintien d'un `context/prive/` exclu : un identifiant Smoobu ou un code de boîtier à clés n'a pas sa place dans un historique Git, quelle que soit la visibilité.

Les chiffres agrégés, eux, sont faits pour être versionnés : chiffre d'affaires, ADR, taux d'occupation, marges. C'est précisément le contexte qui manque à Claude pour travailler la tarification.

## Les fichiers

| Fichier | Usage |
|---|---|
| `marche-a-suivre.md` | Les étapes à exécuter sur la machine de Philippe, dans l'ordre |

## Ce qui est déjà fait

Le `.gitignore` est modifié et ses règles sont vérifiées. Il reste à exécuter la marche à suivre.
