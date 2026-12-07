# Relevé du 6 décembre 2026, régression confirmée

Mesures prises le 6 décembre 2026 vers 18h15, même poste qu'au 27 novembre :
MacBook Air sous macOS 12.7.6, interface `en0`, carte Broadcom Wi-Fi 5 (2x2,
plafond matériel 867 Mbps).

Ce fichier complète `bilan-mesures.md` et `procedure-freebox.md`. Il ne les
remplace pas.

---

## 1. Verdict en une ligne

**La connexion Internet n'est pas en cause. Le problème est entièrement sur le
lien Wi-Fi, et plus précisément sur le fait que ce Mac passe par un répéteur
au lieu de parler directement à la Freebox.**

---

## 2. Ce qui prouve que le WAN est sain

| Mesure | Résultat | Lecture |
|---|---|---|
| Ping 8.8.8.8, 25 paquets | 21,1 ms moyenne, 26,3 ms max, écart-type 1,8 ms | Excellent et stable |
| Ping réseau Free `212.27.40.240` | 21,0 ms moyenne, 43,7 ms max | Sain |
| Premier routeur Free, saut 2 | 7,6 ms | Sain |
| Perte de paquets | 0 % sur toutes les cibles | Aucune |
| Erreurs interface `en0` | 0 en entrée, 0 en sortie, 0 collision | Carte saine |
| Sauts jusqu'à Internet | 2, pas de double NAT | Correct, acquis du 27/11 |

La fibre, la Freebox côté WAN et le routage Free n'ont rien à se reprocher.
Inutile d'appeler Free.

---

## 3. Ce qui prouve que le lien Wi-Fi est le goulot

Test de débit **purement local**, téléchargement d'un fichier de 2,9 Mo servi
par la Freebox elle-même sur `192.168.1.254`, sans aucun passage par Internet.
Cinq passes consécutives :

| Passe | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Débit | 39,0 | 40,1 | 37,4 | 37,0 | 43,5 |

Soit **37 à 43 Mbit/s entre ce Mac et sa propre box**, à deux mètres de câble
près. Le lien radio annonce 264 Mbps négociés. On n'en récupère donc que 15 à
16 % en utile, là où un lien sain en rend 40 à 50 %.

Autre signature : le **ping vers la passerelle locale sort à 7,1 ms de moyenne
et 12,7 ms au pire**. Un lien 5 GHz direct vers sa box répond en 2 à 4 ms.
Les 7 ms correspondent à un saut radio intermédiaire.

---

## 4. Régression chiffrée depuis le 27 novembre

| Indicateur | 27 nov., après correction | 6 déc. | Évolution |
|---|---|---|---|
| Débit descendant | 163,6 Mbps | **55,8 Mbps** | divisé par 2,9 |
| Débit montant | 238,3 Mbps | **90,2 Mbps** | divisé par 2,6 |
| Signal | -61 dBm | **-68 dBm** | 7 dB perdus, soit 5x moins de puissance |
| Marge signal/bruit | 34 dB | 28 dB | dégradée |
| Flux spatiaux (NSS) | 2 | **1** | moitié du débit perdue |
| Débit radio négocié | 468 à 585 Mbps | **264 Mbps** | divisé par ~2 |
| Réactivité montante | 547 RPM, Medium | **77 RPM, Low** | effondrée |
| Réactivité descendante | 389 RPM, Medium | **128 RPM, Low** | effondrée |
| Latence passerelle | non relevée | 7,1 ms moy. | saut radio |
| Bande et canal | 5 GHz, canal 40, 80 MHz | identique | inchangé |
| Norme | 802.11ac | identique | inchangé |

La **réactivité** est l'indicateur le plus parlant pour le ressenti. À 77 RPM
en montant, chaque clic attend derrière une file de paquets. C'est exactement
la sensation de lenteur décrite, et elle ne se voit pas sur un simple test de
débit.

Détail anormal : **le montant (90 Mbps) est supérieur au descendant
(55,8 Mbps)**. Sur un lien Wi-Fi direct, c'est l'inverse. Cette inversion est
une signature classique de relais radio.

---

## 5. La cause racine

### 5.1 Le parc d'antennes a changé depuis le 27 novembre

Le scan radio remonte aujourd'hui **six émetteurs qui diffusent tous le même
nom `Freebox-79B748`** :

| Bande | Canal | Niveaux relevés |
|---|---|---|
| 2,4 GHz | 11 | -59 dBm, -65 dBm, -72 dBm |
| 5 GHz | 40 | **-58 dBm**, -67 dBm, **-68 dBm (celui en usage)** |

Le 27 novembre, le répéteur se signalait sous `Freebox-79B748_EXT2G` et
`Freebox-79B748_EXT5G`. **Ces deux noms ont disparu.** Il y a donc eu une
modification de l'installation entre les deux dates : soit du matériel Free
ajouté, soit l'ancien boîtier reconfiguré pour cloner le nom principal.

### 5.2 Ce Mac est accroché au mauvais émetteur

- Adresse matérielle de la Freebox, relevée dans la table ARP :
  `38:07:16:79:b7:48`. Les trois derniers octets `79 b7 48` correspondent bien
  au nom `Freebox-79B748`.
- Adresse de l'émetteur auquel ce Mac est associé, relevée dans `ioreg` :
  `3a:07:16:f2:b1:a4`.

Même préfixe constructeur `38:07:16`, donc **du matériel Free dans les deux
cas**, mais un numéro de série totalement différent. Ce n'est pas la Freebox.
C'est un répéteur Free.

Et il est accroché au plus faible : **-68 dBm alors qu'un émetteur 5 GHz à
-58 dBm est disponible sur le même canal 40**. Dix décibels d'écart, soit dix
fois la puissance, ignorés.

### 5.3 Pourquoi cela coûte si cher

Trois pénalités qui se cumulent :

1. **Le partage de temps d'antenne.** Un répéteur radio parle à la box et au
   client sur la même radio. Il divise mécaniquement le débit par deux, au
   mieux.
2. **La chute à un seul flux spatial.** La carte de ce Mac en gère deux. Le
   passage de NSS 2 à NSS 1 retire la moitié du débit restant. Un répéteur en
   maillage réserve souvent un flux à sa liaison vers la box, et ne laisse
   qu'un flux aux clients.
3. **Le nom de réseau unique sur six antennes.** C'est la cause de fond. Le
   point 1 de `procedure-freebox.md`, séparer les noms de réseau, **n'a jamais
   été appliqué**. Avec un seul nom, aucun appareil ne peut choisir son
   émetteur. Il s'accroche au premier vu et n'en bouge plus, même quand un
   émetteur dix fois plus fort est à portée. Le problème est passé de deux
   antennes à six, donc il s'est aggravé.

---

## 6. Hiérarchie des actions

### Immédiat, coût nul

1. **Couper puis rallumer le Wi-Fi du Mac.** Force une nouvelle association,
   qui a une chance de tomber sur l'émetteur à -58 dBm. Gain attendu si elle
   réussit : retour vers 120 à 160 Mbps. Palliatif, à refaire après chaque
   réveil de la machine.
2. **Identifier qui est accroché à quoi.** Dans Freebox OS ou l'application
   Freebox Connect, la liste des appareils indique l'antenne de rattachement
   de chacun. À relever pour le Mac, pour l'appareil LPG de l'institut et pour
   la tiny house.

### Structurant, à décider

3. **Séparer les noms de réseau**, point 1 de `procedure-freebox.md`, toujours
   en attente. Attention : sur un maillage Free, les répéteurs recopient le nom
   de la box. La séparation 2,4 / 5 GHz reste utile, mais elle ne suffira pas à
   choisir entre box et répéteur.
4. **Câbler ce Mac en Ethernet.** Adaptateur sur le port Thunderbolt, vers un
   port de la Freebox Ultra. C'est la seule action qui supprime le problème au
   lieu de l'atténuer, et elle était déjà la conclusion du 27 novembre. Si le
   poste de travail est fixe, c'est le meilleur rapport résultat / effort de
   toute cette liste.
5. **Reprendre le chiffrage de couverture**, voir
   `couverture-tiny-house-chiffrage.md`. Les trois points à desservir restent
   la maison, l'institut de Nadia avec son appareil LPG, et la tiny house.

### Rappel de prudence, inchangé

L'ancien répéteur ne doit **pas** être débranché avant qu'une infrastructure de
remplacement soit installée et vérifiée. L'appareil LPG de Nadia en dépend,
c'est un outil de travail.

---

## 7. Réponses de Philippe, 6 décembre 2026

**Emplacement du Mac :** pièce voisine de la Freebox, un seul mur de séparation.

**Changement d'installation :** aucune intervention de sa part. Le parc
d'antennes a donc évolué seul.

### Ce que ces deux réponses tranchent

**L'accrochage au répéteur est une anomalie, pas une fatalité de distance.**
À un mur de la box, la Freebox devrait se présenter entre -55 et -62 dBm.
L'émetteur 5 GHz mesuré à **-58 dBm sur le canal 40 est donc très probablement
la Freebox elle-même**, à confirmer par son adresse matérielle. Le Mac lui
préfère un répéteur à -68 dBm. Il n'y a aucune raison technique à cela, c'est
un client collant au sens strict.

Conséquence : le potentiel récupérable est le niveau du 27 novembre, soit
**environ 160 Mbps descendants et 2 flux spatiaux**, et non 55,8 Mbps.

**Un changement non sollicité oriente vers une mise à jour Freebox OS.** Deux
hypothèses à vérifier, dans cet ordre :

1. **Le Freebox Player utilisé comme répéteur.** Free active cette fonction
   par mise à jour sur les offres Ultra. Le Player porte une adresse
   matérielle du même préfixe constructeur `38:07:16` que la box, ce qui
   colle avec l'adresse relevée `3a:07:16:f2:b1:a4`, et il diffuse le nom
   principal, pas un nom en `_EXT`. C'est l'hypothèse la plus probable.
2. **L'activation automatique du maillage Wi-Fi** sur la Freebox, qui aurait
   absorbé l'ancien boîtier ou ajouté une diffusion supplémentaire.

Les deux se vérifient au même endroit, voir le point 8.

---

## 8. Marche à suivre, par ordre de rendement

### Étape 1, deux minutes, gain immédiat probable

Dans la barre de menus du Mac, **maintenir la touche Option enfoncée et
cliquer sur l'icône Wi-Fi**. Le menu affiche alors l'adresse de l'émetteur
(`BSSID`), le niveau de signal (`RSSI`) et le débit négocié.

- Si le `BSSID` affiché commence par `3a:07:16:f2`, le Mac est bien sur le
  répéteur.
- Toujours avec Option enfoncée, choisir **Déconnecter de Freebox-79B748**,
  puis se reconnecter.
- Relever à nouveau `RSSI` et débit négocié. Cible : **-58 dBm ou mieux, et un
  débit négocié au-delà de 400 Mbps**.

Variante en ligne de commande, qui force proprement la réassociation :

```
sudo ifconfig en0 disassociate
```

### Étape 2, identifier les trois émetteurs Free

Dans Freebox OS sur `http://192.168.1.254`, section **Wi-Fi**, sous-section
des répéteurs ou des points d'accès. Relever pour chacun :

- son adresse matérielle, pour savoir lequel est `3a:07:16:f2:b1:a4`
- sa nature : serveur Freebox, Player, répéteur Free
- la liste des appareils rattachés

Objectif : savoir si le Player fait répéteur, et où sont rattachés le Mac,
l'appareil LPG de l'institut et les équipements de la tiny house.

### Étape 3, si le Player fait répéteur sans servir à rien

Le désactiver. Un répéteur mal placé, à un mur de la box, ne couvre rien de
plus que la box et ne fait que capter des clients pour les ralentir. Il nuit
sans rien apporter.

À ne faire **qu'après** avoir vérifié qu'aucun appareil utile n'en dépend, et
en particulier pas l'appareil LPG de Nadia.

### Étape 4, correctif définitif pour ce poste

**Câbler le Mac en Ethernet.** Adaptateur Thunderbolt vers RJ45, câble
catégorie 6 jusqu'à un port de la Freebox Ultra, à un mur de distance. Budget
de l'ordre de 30 à 40 €.

Résultat : **1 Gbit/s au lieu de 55 Mbps**, soit un facteur 18, zéro
variabilité, zéro client collant, et le problème ne reviendra jamais. C'était
déjà la conclusion du 27 novembre. À un seul mur de distance, plus rien ne la
justifie de reporter.

### Étape 5, le reste du réseau

Les points 1, 2, 3 et 6 de `procedure-freebox.md` restent valables et non
appliqués, en particulier la séparation des noms de bande et la création du
réseau invités pour la tiny house.

Le rappel de prudence reste entier : **l'ancien répéteur ne se débranche pas**
avant qu'une infrastructure de remplacement soit installée et vérifiée pour
l'institut.
