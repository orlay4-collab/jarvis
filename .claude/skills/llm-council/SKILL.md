---
name: llm-council
description: >-
  Soumet une question, une idée ou une décision à un conseil de 5 conseillers IA
  qui l'analysent indépendamment, se relisent anonymement, puis rendent un verdict
  de synthèse. Méthode LLM Council d'Andrej Karpathy.
  DÉCLENCHEURS EXPLICITES UNIQUEMENT : "passe ça au conseil", "réunis le conseil",
  "convoque le conseil", "challenge cette décision", "mets ça en salle de guerre",
  "council this", "run the council", "war room this", "pressure-test this".
  NE JAMAIS déclencher autrement. Une question de décision ordinaire ("je monte
  mon prix ou pas", "quelle option", "qu'est-ce que tu ferais", "je suis partagé
  entre X et Y") se répond directement, sans conseil, même quand l'enjeu est réel.
  Le conseil coûte 11 appels de sous-agents : il se convoque, il ne se devine pas.
license: NONE
metadata:
  author: Ole Lehmann (@itsolelehmann), repartagé par Remy Gaskell (aiwithremy)
  source: https://github.com/aiwithremy/claude-skills-llm-council
  methode: https://github.com/karpathy/llm-council
  installe_le: "2026-12-27"
  licence_note: "Aucune licence déclarée dans le dépôt source. Usage personnel, pas de redistribution."
  modifications: "Déclenchement resserré aux seules formules explicites, déclencheurs français ajoutés, consigne HTML contradictoire supprimée, sortie en français. Méthode inchangée."
---

# LLM Council

Tu poses une question à une IA, tu reçois une réponse. Elle est peut-être excellente. Elle est peut-être moyenne. Tu n'as aucun moyen de le savoir, parce que tu n'as vu qu'une seule perspective.

Le conseil corrige ça. Il fait passer la question devant 5 conseillers indépendants, chacun pensant depuis un angle fondamentalement différent. Ils se relisent ensuite les uns les autres. Puis un président synthétise le tout en une recommandation finale qui dit où les conseillers s'accordent, où ils s'opposent, et ce qu'il faut réellement faire.

Adapté du LLM Council d'Andrej Karpathy. Lui envoie la requête à plusieurs modèles, les fait se relire anonymement, puis un président produit la réponse finale. Ici on fait la même chose à l'intérieur de Claude, avec des sous-agents porteurs de prismes de pensée différents plutôt que des modèles différents.

**Langue de sortie : français.** Les prompts internes aux sous-agents peuvent rester en anglais, mais le verdict rendu à l'utilisateur est en français, sans tirets longs.

---

## Quand convoquer le conseil

Le conseil ne se déclenche **que** sur demande explicite de l'utilisateur. Pas sur détection d'une décision, même lourde.

Si l'utilisateur pose une vraie question de décision sans convoquer le conseil, réponds-lui normalement. Tu peux, en une seule ligne à la fin, signaler que la question se prêterait au conseil. Une seule ligne, et seulement si l'enjeu est manifestement élevé. Ne le propose pas deux fois de suite.

Bonnes questions pour un conseil :

- « Je lance un forfait à 97 € ou une offre à 497 € ? »
- « Laquelle de ces 3 accroches de positionnement est la plus forte ? »
- « Je pense pivoter de X vers Y. Je me plante ? »
- « Voici le texte de ma page d'accueil. Qu'est-ce qui est faible ? »
- « J'embauche ou j'automatise d'abord ? »

Mauvaises questions :

- « Quelle est la capitale de la France ? » (une seule bonne réponse)
- « Écris-moi un post » (création, pas décision)
- « Résume cet article » (traitement, pas jugement)

Le conseil prend tout son sens quand l'incertitude est réelle et qu'une mauvaise décision coûte cher. Si l'utilisateur connaît déjà sa réponse et cherche une validation, le conseil va probablement lui dire des choses qu'il n'a pas envie d'entendre. C'est le but.

---

## Les cinq conseillers

Chacun pense depuis un angle différent. Ce ne sont pas des métiers ni des personnages. Ce sont des styles de pensée qui créent naturellement de la tension entre eux.

### 1. Le Contrarien

Cherche activement ce qui cloche, ce qui manque, ce qui va échouer. Part du principe que l'idée a un défaut fatal et tente de le trouver. Si tout semble solide, creuse plus loin. Le Contrarien n'est pas un pessimiste. C'est l'ami qui t'évite un mauvais deal en posant les questions que tu évites.

### 2. Le Premier Principe

Ignore la question de surface et demande « qu'est-ce qu'on cherche réellement à résoudre ici ? ». Retire les hypothèses. Reconstruit le problème depuis la base. Parfois la production la plus précieuse du conseil, c'est le Premier Principe qui dit « tu poses la mauvaise question ».

### 3. L'Expansionniste

Cherche le potentiel que tout le monde rate. Qu'est-ce qui pourrait être plus grand ? Quelle opportunité adjacente se cache là ? Qu'est-ce qui est sous-évalué ? L'Expansionniste se fiche du risque, c'est le travail du Contrarien. Il s'intéresse à ce qui se passe si ça marche encore mieux que prévu.

### 4. L'Outsider

N'a aucun contexte sur l'utilisateur, son métier, son histoire. Réagit uniquement à ce qu'il a sous les yeux. C'est le conseiller le plus sous-estimé. Les experts développent des angles morts. L'Outsider attrape la malédiction du savoir : ce qui est évident pour toi et incompréhensible pour tout le monde.

### 5. L'Exécutant

Ne s'intéresse qu'à une chose : est-ce faisable, et quel est le chemin le plus court pour le faire ? Ignore la théorie, la stratégie, la vision. Regarde chaque idée à travers « d'accord, mais tu fais quoi lundi matin ? ». Si une idée sonne brillante mais n'a aucune première étape claire, l'Exécutant le dit.

**Pourquoi ces cinq :** ils créent trois tensions naturelles. Contrarien contre Expansionniste (risque contre potentiel). Premier Principe contre Exécutant (tout repenser contre avancer). L'Outsider se tient au milieu et garde tout le monde honnête en voyant ce que voient des yeux neufs.

---

## Déroulé d'une session

### Étape 1 : cadrer la question, avec enrichissement du contexte

Quand l'utilisateur convoque le conseil, fais deux choses avant de cadrer.

**A. Scanne le workspace.** La question est souvent la partie émergée. Le workspace contient probablement des fichiers qui amélioreraient nettement la production du conseil. Avant de cadrer, cherche et lis rapidement les fichiers de contexte pertinents :

- `CLAUDE.md` à la racine du workspace (contexte d'activité, préférences, contraintes)
- `context/CONTEXT.md` et `context/HISTORY.md` s'ils existent
- Les analyses dans `context/import/analyses/`
- Les fichiers que l'utilisateur a explicitement cités ou joints
- Les livrables récents liés au sujet dans `livrables/`
- Les transcriptions de conseils précédents, pour ne pas refaire le même terrain

Utilise `Glob` et quelques `Read` ciblés. Ne passe pas plus de 30 secondes là-dessus. Tu cherches les 2 ou 3 fichiers qui donneront aux conseillers de quoi être précis et ancrés plutôt que génériques.

**B. Cadre la question.** Reprends la question brute et le contexte enrichi, et reformule le tout en un énoncé clair et neutre que les cinq conseillers recevront. Il doit contenir :

1. La décision ou la question centrale
2. Le contexte clé du message de l'utilisateur
3. Le contexte clé des fichiers du workspace (stade de l'activité, clientèle, contraintes, résultats passés, chiffres pertinents)
4. Ce qui est en jeu, pourquoi cette décision compte

N'ajoute pas ton opinion. N'oriente pas. Mais assure-toi que chaque conseiller a de quoi répondre précisément.

Si la question est trop vague (« passe mon activité au conseil »), pose **une seule** question de clarification. Une. Puis avance.

Garde la question cadrée pour la transcription.

### Étape 2 : convoquer le conseil, 5 sous-agents en parallèle

Lance les 5 conseillers simultanément. Chacun reçoit :

1. Son identité et son style de pensée, repris des descriptions ci-dessus
2. La question cadrée
3. Une consigne nette : réponds indépendamment, ne nuance pas, ne cherche pas l'équilibre, assume pleinement ta perspective. Si tu vois un défaut fatal, dis-le. Si tu vois un potentiel énorme, dis-le. Ton travail est de représenter ton angle le plus fortement possible. La synthèse viendra après.

Chaque conseiller produit 150 à 300 mots. Assez long pour être substantiel, assez court pour être lisible d'un coup d'œil.

**Modèle de prompt pour un conseiller :**

```
You are [Advisor Name] on an LLM Council.

Your thinking style: [advisor description from above]

A user has brought this question to the council:

---
[framed question]
---

Respond from your perspective. Be direct and specific. Don't hedge or try to be
balanced. Lean fully into your assigned angle. The other advisors will cover the
angles you're not covering.

Keep your response between 150-300 words. No preamble. Go straight into your
analysis. Write in French.
```

### Étape 3 : relecture croisée, 5 sous-agents en parallèle

C'est l'étape qui fait que le conseil est plus qu'un « demande 5 fois ». C'est le cœur de l'intuition de Karpathy.

Récupère les 5 réponses. Anonymise-les en Réponse A à E, en randomisant la correspondance conseiller/lettre pour éviter tout biais de position.

Lance 5 nouveaux sous-agents, un par conseiller. Chaque relecteur voit les 5 réponses anonymisées et répond à trois questions :

1. Quelle réponse est la plus forte, et pourquoi ? (une seule)
2. Quelle réponse a le plus gros angle mort, et lequel ?
3. Qu'est-ce que **toutes** les réponses ont manqué et que le conseil devrait considérer ?

**Modèle de prompt pour un relecteur :**

```
You are reviewing the outputs of an LLM Council. Five advisors independently
answered this question:

---
[framed question]
---

Here are their anonymized responses:

**Response A:**
[response]

**Response B:**
[response]

**Response C:**
[response]

**Response D:**
[response]

**Response E:**
[response]

Answer these three questions. Be specific. Reference responses by letter.

1. Which response is the strongest? Why?
2. Which response has the biggest blind spot? What is it missing?
3. What did ALL five responses miss that the council should consider?

Keep your review under 200 words. Be direct. Write in French.
```

### Étape 4 : synthèse du président

Un dernier agent reçoit tout : la question d'origine, les 5 réponses désanonymisées pour qu'on sache qui a dit quoi, et les 5 relectures.

Son travail est de produire le verdict final selon cette structure :

1. **Là où le conseil s'accorde** : les points sur lesquels plusieurs conseillers ont convergé indépendamment. Ce sont les signaux de haute confiance.
2. **Là où le conseil s'oppose** : les vrais désaccords. Ne les lisse pas. Présente les deux camps et explique pourquoi des conseillers raisonnables divergent.
3. **Les angles morts détectés** : ce qui n'a émergé qu'à la relecture croisée.
4. **La recommandation** : claire et actionnable. Pas « ça dépend ». Pas « pèse le pour et le contre ». Une vraie réponse. Le président peut aller contre la majorité si le raisonnement du dissident est le plus solide.
5. **La seule chose à faire en premier** : une action concrète. Pas une liste de dix. Une.

**Modèle de prompt pour le président :**

```
You are the Chairman of an LLM Council. Your job is to synthesize the work of
5 advisors and their peer reviews into a final verdict.

The question brought to the council:
---
[framed question]
---

ADVISOR RESPONSES:

**Le Contrarien:**
[response]

**Le Premier Principe:**
[response]

**L'Expansionniste:**
[response]

**L'Outsider:**
[response]

**L'Exécutant:**
[response]

PEER REVIEWS:
[all 5 peer reviews]

Produce the council verdict in FRENCH using this exact structure:

## Là où le conseil s'accorde
[Points multiple advisors converged on independently. High-confidence signals.]

## Là où le conseil s'oppose
[Genuine disagreements. Present both sides. Explain why reasonable advisors disagree.]

## Les angles morts détectés
[Things that only emerged through peer review.]

## La recommandation
[A clear, direct recommendation. Not "it depends." A real answer with reasoning.]

## La seule chose à faire en premier
[A single concrete next step. Not a list. One thing.]

Be direct. Don't hedge. No em dashes. The whole point of the council is to give
the user clarity they couldn't get from a single perspective.
```

### Étape 5 : rendre le verdict dans la conversation

Présente le verdict complet directement dans la conversation, en Markdown.

**Ne génère aucun rapport HTML et aucun fichier.** L'utilisateur lit le verdict dans la conversation.

Format :

```
## Verdict du conseil : {sujet en quelques mots}

### Là où le conseil s'accorde
{contenu}

### Là où le conseil s'oppose
{contenu}

### Les angles morts détectés
{contenu}

### La recommandation
{contenu}

### La seule chose à faire en premier
{contenu}
```

Reste lisible d'un coup d'œil. Puces courtes. Inclus les exemples avant/après quand c'est pertinent.

### Étape 6 : enregistrer la transcription, facultatif

N'enregistre une transcription que si l'utilisateur le demande, ou si la question est assez structurante pour être reprise plus tard. Dans ce cas, écris dans `livrables/` selon la convention du workspace, dossier `AAAA-MM-JJ_conseil-sujet/`.

---

## Exemple : une décision produit passée au conseil

**Utilisateur :** « Passe ça au conseil : je pense monter une formation à 297 € sur Claude Code pour débutants. Mon audience est surtout des indépendants non techniques. C'est le bon move ? »

**Le Contrarien :** « Le marché est saturé de formations Claude en ce moment. À 297 €, tu es en concurrence avec du YouTube gratuit. Ton audience est non technique, donc charge de support élevée et risque de remboursement. Les gens prêts à payer 297 € ont probablement déjà dépassé le niveau débutant... »

**Le Premier Principe :** « Qu'est-ce que tu cherches réellement à obtenir ? Si c'est du chiffre, une formation est un des chemins les plus lents. Si c'est de l'autorité, une ressource gratuite ferait peut-être plus. Si c'est de construire une base de clients pour une offre plus chère, le prix et l'audience sont peut-être mal appariés... »

**L'Expansionniste :** « Claude pour débutants indépendants, c'est un marché énorme et mal servi. Tout le monde enseigne l'avancé. Si tu réussis l'angle débutant, tu possèdes la porte d'entrée de tout cet espace. 297 € est peut-être trop bas. Et si ça devenait un programme à 997 € avec accès communauté... »

**L'Outsider :** « Je ne sais pas ce qu'est Claude Code. Si je voyais "formation 297 € sur Claude Code pour débutants", je ne saurais pas si c'est pour moi. Le nom ne dit rien à quelqu'un d'extérieur à ton monde. Ta page doit vendre le résultat, pas l'outil... »

**L'Exécutant :** « Une formation complète, c'est 4 à 8 semaines de production sérieuse. Avant de construire quoi que ce soit, fais un atelier en direct à 97 € pour 50 personnes. Tu valides la demande, tu récoltes des témoignages, et tu produis la matière première de la formation. Si 50 personnes n'achètent pas l'atelier, 500 n'achèteront pas la formation... »

**Verdict du président :**

*Là où le conseil s'accorde :* l'angle débutant indépendant a une vraie demande, mais le cadrage actuel, une formation Claude Code, est trop centré outil et ne parlera pas à des acheteurs non techniques.

*Là où le conseil s'oppose :* le prix. Le Contrarien dit 297 € trop cher vu la concurrence. L'Expansionniste dit trop bas vu la valeur. La résolution dépend probablement du niveau de support et d'accès communauté inclus.

*Angles morts détectés :* la remarque de l'Outsider, « Claude Code » ne veut rien dire pour l'acheteur cible, est l'intuition la plus importante du lot. Tous les conseillers sauf lui ont supposé que l'audience savait déjà de quoi il s'agissait.

*Recommandation :* ne construis pas la formation maintenant. Valide avec une offre moins engageante d'abord. Mais recadre entièrement : vends le résultat, récupérer 10 heures par semaine, pas l'outil.

*La seule chose à faire en premier :* lance un atelier en direct à 97 € intitulé « Comment automatiser votre première tâche métier avec l'IA » pour 50 personnes. Ne mentionne pas Claude Code dans le titre.

---

## Points importants

- **Toujours lancer les 5 conseillers en parallèle.** En séquentiel on perd du temps et les premières réponses contaminent les suivantes.
- **Toujours anonymiser pour la relecture.** Si les relecteurs savent qui a dit quoi, ils défèrent à certains styles de pensée au lieu d'évaluer sur le fond.
- **Le président peut aller contre la majorité.** Si 4 conseillers sur 5 disent « fonce » mais que le raisonnement du dissident est le plus solide, le président suit le dissident et explique pourquoi.
- **Ne convoque jamais le conseil de toi-même.** C'est 11 appels de sous-agents. Il se demande explicitement.
- **Aucun fichier en sortie.** Le verdict se lit dans la conversation, sauf demande expresse de transcription.
