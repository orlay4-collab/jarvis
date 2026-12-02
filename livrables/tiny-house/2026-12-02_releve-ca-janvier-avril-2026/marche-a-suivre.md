# Relever le CA du 11 janvier au 1er mai 2026

Marche à suivre, extranets Airbnb et Booking.com. Établie le 2 décembre 2026.

---

## Pourquoi ce relevé

C'est le seul chiffre qui manque pour trancher le micro-BIC.

| | Montant |
|---|---|
| CA hébergement vérifié, toutes sources, au 9 novembre 2026 | **12 593,62 €** |
| Dont période antérieure à mai 2026 | **216,40 €** seulement, 2 réservations Abritel et GreenGo |
| Airbnb, Booking et direct du 11 janvier au 1er mai 2026 | **inconnu** |
| Extrapolation grossière de cette période | environ 4 160 € |
| Total 2026 si l'extrapolation se vérifie | **environ 16 755 €** |

Le plafond du micro-BIC non classé est de **15 000 €**. Selon que le relevé donne
2 000 € ou 4 500 €, tu es sous le plafond ou au-dessus, et ce n'est pas la même
décision fiscale.

### Ce que le CA conditionne, et ce qu'il ne conditionne pas

TMI du foyer : **11 %**, confirmée le 2 décembre 2026.

| Effet du classement | Dépend du CA relevé ? | Ordre de grandeur |
|---|---|---|
| **Régime social** : micro-social à 6 % du CA si classé, bascule en SSI au réel si non classé | oui, proportionnellement | **plus de 2 000 €/an**, le poste principal |
| **Abattement micro-BIC** : 50 % au lieu de 30 %, donc 20 % d'assiette en moins, imposée à la TMI de 11 % | oui, à **2,2 % du CA** | 277 € sur le CA vérifié |
| **Plafond du micro-BIC** : 15 000 € non classé contre 83 600 € classé | **c'est ici que le relevé tranche** | perte du régime, ou non |
| **Taxe de séjour** : forfait au lieu du proportionnel à 7,2 % effectif | non | à chiffrer séparément |

**Le gros de l'enjeu est social, pas fiscal.** L'abattement ne pèse que 277 € sur
le CA vérifié, parce que les cotisations en micro-social se calculent sur le
chiffre d'affaires et non sur la base après abattement. Détail complet dans
`livrables/tiny-house/2026-11-17_classement-meuble-tourisme/plan-action-classement.md`,
qui estime le gain total du classement entre **1 500 et 3 500 € par an**.

**Ce que ce relevé décide vraiment : si tu franchis 15 000 € ou non.** C'est la
question du régime, pas celle de quelques centaines d'euros d'abattement.

> **Réserve, reprise de l'analyse du 17 novembre :** les sources divergent sur le
> sort du micro-social pour les meublés non classés en 2026, et aucune ne cite
> directement le texte. **À faire confirmer par l'Urssaf ou un comptable.** Le
> taux dépend aussi du régime d'affiliation réel de l'entreprise individuelle
> créée le 15 avril 2026.

---

## ⚠️ Les cinq règles de cohérence, à lire avant de commencer

Si tu ne respectes pas ces règles, le chiffre relevé ne sera pas comparable aux
12 593,62 € déjà établis, et le total sera faux.

**1. Filtre sur la date d'arrivée, jamais sur la date de versement.**
L'export Smoobu du 9 novembre est construit sur les **arrivées** du 1er janvier
au 31 décembre 2026. Les extranets affichent par défaut les versements, qui
tombent souvent un mois plus tard. Une arrivée du 28 avril payée le 15 mai doit
compter dans cette période.

**2. Prends le montant brut, avant commission.**
Les 12 593,62 € sont du brut : la part Airbnb y figure à 5 001,70 € avec
904,24 € de commission comptés séparément. Si tu relèves du net, tu
sous-estimeras de 10 à 18 %.

**3. Exclus la taxe de séjour.**
Attention, les deux plateformes ne la traitent pas pareil. Pour **Booking.com**,
le montant affiché l'inclut, il faut la retirer. Pour **Airbnb**, elle est
collectée en sus, le montant est déjà net de taxe.

**4. Note séparément les frais de ménage, s'il y en a.**
Les 12 593,62 € sont du « CA hébergement ». Si tu facturais des frais de ménage
sur cette période, ils ne sont peut-être pas dans ce périmètre. **Mais pour le
plafond fiscal, ils comptent**, car le micro-BIC se juge sur l'ensemble des
recettes encaissées. Relève-les dans une colonne à part, on tranchera ensuite.

**5. Écarte les annulations, mais garde les montants conservés.**
Une réservation annulée ne compte pas. En revanche, si tu as encaissé un
non-remboursable sur une annulation, cette somme est une recette.

---

## Airbnb

### Chemin

1. Connecte-toi sur `airbnb.fr`, puis passe en mode hôte.
2. Va dans l'historique des transactions : `airbnb.fr/users/transaction_history`
3. Trois onglets s'affichent, dont un onglet **« Brut »** ou **« Revenus bruts »**.
   C'est celui-là qu'il te faut, pas « Terminé » ni « Versements ».
4. Règle la période sur **janvier à avril 2026**.
5. Clique sur **« Exporter au format CSV »**.

Si l'interface a changé de libellés, le repère fiable est le menu **Revenus** ou
**Gains** depuis le tableau de bord hôte, puis la vue par réservation et non par
versement.

### Ce que tu cherches dans le CSV

Les colonnes utiles :

| Colonne | Usage |
|---|---|
| Date d'arrivée, ou `Start date` | sert à filtrer la période |
| Nuits | contrôle de cohérence |
| **Montant brut**, ou `Gross earnings` | **c'est le chiffre à retenir** |
| Frais de service hôte | ne pas soustraire, juste noter |
| Taxes de séjour | déjà hors montant brut chez Airbnb |
| Frais de ménage, si la colonne existe | à noter à part |

### Piège Airbnb

L'export CSV se fait **par année civile et par mois**. Si le sélecteur ne te
propose que 2026 complet, exporte tout et filtre ensuite sur la date d'arrivée
dans le tableur. Ne te fie pas à la colonne de date de versement.

---

## Booking.com

### Chemin

1. Connecte-toi sur `admin.booking.com`.
2. Menu **Réservations**.
3. Ouvre les filtres et choisis **« Date d'arrivée »** comme critère, pas
   « Date de réservation ».
4. Période : **du 11 janvier au 30 avril 2026**.
5. Statut : réservations **honorées**, en excluant les annulations.
6. Clique sur **« Télécharger »** ou **« Exporter »**, en XLS ou CSV.

### Voie alternative, si l'export te résiste

Menu **Finance**, puis **Relevés**. Tu y trouveras les factures de commission
mensuelles de janvier à avril 2026. Chaque relevé indique le montant des
réservations de la période et la commission prélevée. C'est moins précis que
l'export par réservation, mais suffisant pour un ordre de grandeur fiable.

### Piège Booking.com, le plus important

**Le montant affiché par Booking inclut la taxe de séjour.** Il faut la retirer
pour rester cohérent avec les 12 593,62 €.

Repère issu de ton propre export 2026 : le montant brut affiché par Booking
était de **5 078,29 €**, dont **271,69 €** de taxe de séjour, pour **4 806,60 €**
de CA hébergement réel.

La taxe représente donc **5,35 % du montant brut affiché**. Si tu ne peux pas
isoler la taxe ligne par ligne :

```
CA hébergement  =  montant brut Booking  ×  0,9465
```

Exemple : 2 000 € affichés par Booking donnent 1 893 € de CA hébergement.

Signale-le moi si tu passes par ce raccourci, je marquerai le chiffre comme
approché plutôt que vérifié.

---

## Le direct, à ne pas oublier

Sur cette période, Smoobu n'était pas encore en service. Les réservations
directes ne sont donc dans aucun système.

À vérifier dans tes propres traces :

- **Stripe**, si le compte existait déjà à cette date
- **PayPal**
- **Relevés bancaires** de janvier à avril 2026, virements de particuliers
- **Encaissements en espèces**, de mémoire ou sur ton agenda papier

Note aussi, dans le même mouvement, la question restée ouverte de l'été :
**combien de nuits ont réellement été encaissées en espèces entre le 24 juin et
le 22 septembre 2026 ?** Onze au maximum, d'après le recoupement du 9 novembre.

---

## Tableau à me rapporter

Recopie ce tableau rempli, ou envoie-moi les exports brutes, je ferai le calcul.

| Canal | Nuits | CA hébergement brut, hors taxe de séjour | Frais de ménage, s'il y en a | Commission |
|---|---|---|---|---|
| Airbnb | | | | |
| Booking.com | | | | |
| Site internet | | | | |
| Réservation directe, virement | | | | |
| Espèces | | | | |
| **Total 11 janvier au 1er mai 2026** | | | | |

Déjà connu et à ne pas recompter :

| Canal | Dates | Nuits | Brut |
|---|---|---|---|
| Abritel | 15 au 17 avril 2026 | 2 | 147,60 € |
| GreenGo | 21 au 22 mars 2026 | 1 | 68,80 € |

Et pour l'été :

| Question | Réponse |
|---|---|
| Nuits encaissées en espèces du 24 juin au 22 septembre 2026 | |
| Montant correspondant | |

---

## Ce que je ferai avec

1. Je consolide le CA 2026 définitif, toutes sources.
2. Je tranche si le plafond de 15 000 € est franchi ou non.
3. Je te donne le gain du classement en montant ferme, en reprenant les trois effets, social, fiscal et taxe de séjour, et non le seul abattement.
4. Si le plafond est franchi, je reprends l'arbitrage micro-BIC classé contre
   régime réel avec tes tableaux d'amortissement, qui sont dans
   `context/import/financement/` depuis le 17 novembre.
5. Je mets à jour la section fiscale de `context/CONTEXT.md` et je trace dans
   `context/HISTORY.md`.

---

## Durée estimée

Vingt minutes pour Airbnb, vingt minutes pour Booking, le reste dépend de
l'état de tes traces du direct.

Si tu n'as le temps que pour une seule plateforme, **commence par Booking.com** :
avec 27 réservations et 60 nuits sur l'année, c'est ton plus gros canal en
volume, et la voie des relevés de commission y est la plus rapide.
