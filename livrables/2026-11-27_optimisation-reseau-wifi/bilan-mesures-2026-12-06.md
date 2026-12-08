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

---

## 9. Mesures après déconnexion / reconnexion, 8 décembre 2026, 10h20

### 9.1 Ce qui s'est passé

**La réassociation a échoué, et d'une manière instructive : le Mac est tombé
en 2,4 GHz.**

Il n'est pas revenu sur la Freebox. Il s'est accroché à un **troisième
appareil Free**, adresse `3a:07:16:12:ed:90`, sur le canal 11 en 2,4 GHz.

Trois adresses distinctes sont désormais identifiées, toutes de préfixe
constructeur Free `38:07:16` :

| Adresse | Nature |
|---|---|
| `38:07:16:79:b7:48` | la Freebox, confirmé par la table ARP |
| `3a:07:16:f2:b1:a4` | émetteur du 6 décembre, 5 GHz canal 40 |
| `3a:07:16:12:ed:90` | émetteur du 8 décembre, 2,4 GHz canal 11 |

Il y a donc **deux appareils Free émetteurs en plus de la box**.

### 9.2 Relevé comparatif

| Indicateur | 27 nov. | 6 déc. | **8 déc.** |
|---|---|---|---|
| Bande et canal | 5 GHz, 40 | 5 GHz, 40 | **2,4 GHz, 11** |
| Largeur de canal | 80 MHz | 80 MHz | **20 MHz** |
| Norme | 802.11ac | 802.11ac | **802.11n** |
| Signal | -61 dBm | -68 dBm | **-56 dBm** |
| Bruit | -95 dBm | -96 dBm | **-101 dBm** |
| Marge signal/bruit | 34 dB | 28 dB | **45 dB** |
| Flux spatiaux (NSS) | 2 | 1 | **2** |
| Indice MCS | 6 | 6 | **15, le maximum** |
| **Plafond radio** | 867 Mbps | 867 Mbps | **144 Mbps** |
| Débit radio négocié | 468 à 585 | 264 | 145 |
| Débit descendant | 163,6 Mbps | 55,8 Mbps | **70,2 Mbps** |
| Débit montant | 238,3 Mbps | 90,2 Mbps | **64,7 Mbps** |
| Réactivité montante | 547 RPM | 77 RPM | 123 RPM, Low |
| Réactivité descendante | 389 RPM | 128 RPM | 120 RPM, Low |
| Latence passerelle moy. | non relevée | 7,1 ms | **27,2 ms** |
| Latence passerelle max. | non relevée | 12,7 ms | **144,6 ms** |
| Écart-type passerelle | non relevée | 1,9 ms | **36,6 ms** |
| Latence 8.8.8.8 moy. | non relevée | 21,1 ms | 34,7 ms |
| Débit local, 5 passes | non relevé | 37 à 43,5 | **20,5 à 49,1** |

### 9.3 La lecture, qui est contre-intuitive

**Le lien radio est maintenant excellent. C'est la bande qui est mauvaise.**

- Signal à -56 dBm, bruit à -101 dBm, soit **45 dB de marge**, le meilleur
  relevé des trois dates.
- NSS 2 et **MCS 15, qui est l'indice maximal** du 802.11n en 2 flux.
- Autrement dit, le Mac exploite ce lien à 100 % de ce qu'il peut donner.

Le problème est que ce lien plafonne à **144 Mbps au lieu de 867**, parce que
le 2,4 GHz en 20 MHz ne peut pas faire mieux. On est passé d'un bon lien mal
exploité à un lien parfait sur une mauvaise route.

Le débit local s'est en revanche **déstabilisé** : de 37 à 43,5 Mbit/s le
6 décembre, on passe à une fourchette de 20,5 à 49,1 Mbit/s. Et la latence
vers la passerelle explose, de 7,1 ms de moyenne à **27,2 ms, avec des pointes
à 144,6 ms et un écart-type de 36,6 ms**. C'est la signature du 2,4 GHz, bande
encombrée et partagée, cumulée au relais.

### 9.4 Ce que le scan rend indiscutable

Au moment de la mesure, voici ce qui était à portée :

| Bande | Canal | Niveaux relevés |
|---|---|---|
| **5 GHz** | 40 | **-51 dBm**, -56 dBm, -78 dBm |
| 2,4 GHz | 11 | -48 dBm, -51 dBm, -70 dBm |

**Un émetteur 5 GHz à -51 dBm était disponible.** À ce niveau, le Mac
obtiendrait 80 MHz de largeur, le 802.11ac, 2 flux spatiaux et un plafond de
867 Mbps, donc un débit réel de l'ordre de 300 à 400 Mbps.

Le Mac a préféré le 2,4 GHz pour **3 dBm d'écart**, soit un écart négligeable,
et il a payé ce choix par une division du plafond par six.

À -51 dBm à un mur de distance, cet émetteur 5 GHz est selon toute
vraisemblance la Freebox elle-même.

### 9.5 Conclusion opérationnelle

**La séparation des noms de réseau 2,4 et 5 GHz n'est plus une optimisation,
c'est le verrou.** C'était le point 1 de `procedure-freebox.md`, rédigé le
27 novembre, jamais appliqué. Les mesures du 8 décembre en sont la
démonstration directe :

- tant que six antennes et deux bandes partagent un seul nom, **chaque
  reconnexion est un tirage au sort**
- le 6 décembre le tirage a donné un mauvais émetteur en 5 GHz, 55,8 Mbps
- le 8 décembre il a donné un bon émetteur en 2,4 GHz, 70,2 Mbps
- aucune des deux fois le Mac n'a trouvé ce qu'il lui fallait, alors que c'était
  à portée les deux fois

Inutile de refaire des déconnexions / reconnexions. Le tirage au sort ne
s'améliorera pas.

### 9.6 Action, révisée et resserrée

**Priorité 1, Freebox OS, `http://192.168.1.254`, section Wi-Fi.** Séparer les
noms de bande :

| Bande | Nom |
|---|---|
| 2,4 GHz | `Freebox-79B748` |
| 5 GHz | `Freebox-79B748-5G` |

Même mot de passe sur les deux, pour ne rien ressaisir ailleurs. Puis
connecter ce Mac, les téléphones et les tablettes sur le nom en `-5G`.

Gain attendu sur ce poste : **de 70 Mbps à 300 ou 400 Mbps**, et une latence
locale qui retombe de 27 ms à 2 ou 3 ms.

**Si l'option n'existe pas** dans ton Freebox OS, repli déjà prévu le
27 novembre : réduire la **puissance d'émission du 2,4 GHz à 50 %**. Le 5 GHz
devient alors systématiquement le plus fort à proximité, et l'arbitrage
automatique cesse de se tromper.

**Priorité 2.** Identifier les deux appareils Free `f2:b1:a4` et `12:ed:90`
dans Freebox OS, et désactiver celui qui ne sert à rien. Un émetteur à un mur
de la box ne couvre rien de plus qu'elle. Toujours sous la même réserve :
vérifier d'abord qu'aucun appareil utile n'en dépend, l'appareil LPG de Nadia
en particulier.

**Priorité 3.** Le câble Ethernet reste le correctif définitif pour ce poste,
et il rend les deux priorités précédentes sans objet pour lui.

---

## 10. Mesures après séparation des noms, 8 décembre 2026, 11h02

### 10.1 La séparation n'a pas eu lieu

Le scan radio est sans ambiguïté. Le nom **`Freebox-79B748-5G` est diffusé sur
le canal 40 en 5 GHz ET sur le canal 11 en 2,4 GHz** :

| Nom diffusé | Bande | Canal | Niveaux |
|---|---|---|---|
| `Freebox-79B748-5G` | 5 GHz | 40 | -66, -76, -89 dBm |
| `Freebox-79B748-5G` | **2,4 GHz** | **11** | -65, -66, -85 dBm |

Le nom `Freebox-79B748` sans suffixe a complètement disparu du scan.

**Lecture :** le renommage a été appliqué au nom unifié, qui continue de
couvrir les deux bandes. Seule l'étiquette a changé. L'option qui dissocie
réellement les deux bandes, celle qui porte un nom du type « diffuser le même
SSID sur les deux bandes », « SSID unique » ou « Wi-Fi unifié », n'a pas été
désactivée.

Conséquence immédiate : le nom est désormais trompeur. Se connecter à
`Freebox-79B748-5G` ne garantit pas le 5 GHz, et c'est précisément ce qui
s'est produit.

### 10.2 Le Mac est retombé sur l'ancien répéteur générique

Adresse de l'émetteur en cours : **`dc:00:b0:90:28:28`**.

Ce préfixe constructeur n'est pas celui de Free. Pour mémoire :

| Adresse | Préfixe | Nature |
|---|---|---|
| `38:07:16:79:b7:48` | Free | la Freebox |
| `3a:07:16:f2:b1:a4` | Free | appareil Free, 5 GHz, vu le 6 déc. |
| `3a:07:16:12:ed:90` | Free | appareil Free, 2,4 GHz, vu le 8 déc. 10h20 |
| **`dc:00:b0:90:28:28`** | **non Free** | **émetteur tiers, 2,4 GHz, en usage** |

Selon toute vraisemblance, c'est **l'ancien boîtier d'entrée de gamme
identifié le 27 novembre**. Il s'est réaligné sur le nouveau nom de réseau,
comportement classique d'un répéteur universel qui recopie le nom de sa
source.

Le routage reste simple, adresse locale `192.168.1.158` et passerelle
`192.168.1.254`, donc **pas de retour du double NAT**. C'est le seul point
positif de ce relevé.

### 10.3 Relevé comparatif complet

| Indicateur | 27 nov. pire point | 27 nov. après corr. | 6 déc. | 8 déc. 10h20 | **8 déc. 11h02** |
|---|---|---|---|---|---|
| Réseau | `_EXT2G` | `Freebox-79B748` | idem | idem | `...-5G` |
| Émetteur | ancien rép. | Freebox | Free `f2:b1:a4` | Free `12:ed:90` | **tiers `90:28:28`** |
| Bande, canal | 2,4 / 9 | 5 / 40 | 5 / 40 | 2,4 / 11 | **2,4 / 11** |
| Largeur | 20 MHz | 80 MHz | 80 MHz | 20 MHz | **20 MHz** |
| Norme | 802.11n | 802.11ac | 802.11ac | 802.11n | **802.11n** |
| Signal | -74 dBm | -61 dBm | -68 dBm | -56 dBm | **-69 dBm** |
| Bruit | -95 dBm | -95 dBm | -96 dBm | -101 dBm | -98 dBm |
| Marge | 21 dB | 34 dB | 28 dB | 45 dB | **29 dB** |
| NSS | 1 | 2 | 1 | 2 | 2 |
| MCS | - | 6 | 6 | 15 | **10** |
| Plafond radio | 72 Mbps | 867 Mbps | 867 Mbps | 144 Mbps | **144 Mbps** |
| Négocié | 39 Mbps | 468 à 585 | 264 | 145 | **39 Mbps** |
| **Descendant** | 14,4 Mbps | 163,6 Mbps | 55,8 Mbps | 70,2 Mbps | **14,7 Mbps** |
| **Montant** | 3,7 Mbps | 238,3 Mbps | 90,2 Mbps | 64,7 Mbps | **7,8 Mbps** |
| Réactivité montante | 119 RPM | 547 RPM | 77 RPM | 123 RPM | **60 RPM, Low** |
| Réactivité descendante | 169 RPM | 389 RPM | 128 RPM | 120 RPM | 668 RPM, Medium |
| Latence passerelle moy. | - | - | 7,1 ms | 27,2 ms | 12,0 ms |
| Latence passerelle max. | - | - | 12,7 ms | 144,6 ms | 32,0 ms |
| Débit local, 5 passes | - | - | 37 à 43,5 | 20,5 à 49,1 | **12,7 à 18,8** |

### 10.4 Verdict sans détour

**C'est le plus mauvais relevé de toute la série, et il est revenu au niveau du
pire point du 27 novembre.**

- 14,7 Mbps descendants aujourd'hui contre 14,4 Mbps au pire point du
  27 novembre. L'écart n'est pas significatif.
- 7,8 Mbps montants contre 3,7 Mbps.
- Débit radio négocié à **39 Mbps**, identique au 39 Mbps du pire point.
- On est à **11 fois moins** que les 163,6 Mbps obtenus le 27 novembre au soir.

Le Mac est sur le même appareil, dans la même bande, avec les mêmes
conséquences. Trois semaines de travail annulées, non par un mauvais réglage
de la Freebox, mais parce que l'ancien répéteur est toujours là et qu'il
recapte les clients dès qu'un nom unique le lui permet.

### 10.5 Un changement de conditions à élucider

Entre le relevé de 10h20 et celui de 11h02, **tous les niveaux ont chuté
d'environ 15 dB**, et de nouveaux réseaux voisins sont apparus :

| Réseau | 10h20 | 11h02 |
|---|---|---|
| Meilleur 5 GHz du foyer | -51 dBm | -66 dBm |
| Meilleur 2,4 GHz du foyer | -48 dBm | -65 dBm |
| Voisin `Freebox-AFB36B` | -56 dBm | -76 dBm |
| `Livebox-A3C0` | absent | -77 dBm, canal 1 |

Une modification de réglage ne fait pas apparaître de nouveaux voisins ni
chuter uniformément un parc d'antennes de 15 dB. **L'hypothèse de loin la plus
probable est que le Mac a changé de place entre les deux mesures.**

Cela ne change pas le diagnostic de fond, le nom unique et l'ancien répéteur,
mais cela interdit de comparer directement les débits de 10h20 et de 11h02.
À confirmer avant de conclure sur l'ampleur de la régression.

### 10.6 Action

**1. Retourner dans Freebox OS et désactiver l'option de SSID unifié,
pas seulement renommer.** Le renommage seul ne sert à rien, la preuve est au
point 10.1. Ce qu'il faut chercher dans la section Wi-Fi, c'est une case ou un
sélecteur du type « diffuser le même SSID sur les deux bandes », « SSID
unique », « Wi-Fi unifié » ou « bande automatique ». Une fois désactivée,
donner deux noms réellement distincts :

| Bande | Nom |
|---|---|
| 2,4 GHz | `Freebox-79B748-24G` |
| 5 GHz | `Freebox-79B748-5G` |

Le contrôle de réussite est simple : après la modification, les deux noms
doivent apparaître séparément dans la liste des réseaux Wi-Fi du Mac.

**2. Si cette option n'existe pas**, replis par ordre de préférence :

- réduire la **puissance d'émission du 2,4 GHz à 50 %**
- ou désactiver temporairement la bande 2,4 GHz, pour vérifier par élimination
  que le 5 GHz seul donne bien 300 à 400 Mbps sur ce poste

**3. Traiter l'ancien répéteur, qui est le vrai responsable.** Il est sur le
réseau en `dc:00:b0`. Tant qu'il diffuse un nom que le Mac accepte, il
recapturera les clients. Deux options :

- lui donner un nom de réseau **différent et reconnaissable**, ce qui le rend
  visible et évitable sans le débrancher
- ou avancer le remplacement prévu dans
  `couverture-tiny-house-chiffrage.md`, puis le retirer

Rappel de prudence inchangé : **ne pas le débrancher** avant d'avoir vérifié
que l'institut de Nadia et son appareil LPG sont desservis autrement.

**4. Le câble Ethernet n'est plus une option parmi d'autres.** Trois
tentatives de correction par le Wi-Fi, trois résultats dégradés, et un retour
au point de départ. Pour **30 à 40 €**, un adaptateur Thunderbolt vers RJ45 et
un câble catégorie 6 jusqu'à la Freebox donnent **1 Gbit/s stable**, soit
68 fois le débit mesuré aujourd'hui, et rendent sans objet tout l'arbitrage
entre six antennes.

C'est la recommandation principale de ce dossier depuis le 27 novembre. Elle
est maintenant la seule qui soit sûre de fonctionner.

---

## 11. INCIDENT, 8 décembre 2026 : perte des objets connectés

### 11.1 Ce qui s'est passé

Philippe signale que « plus rien ne fonctionne », y compris **les caméras de
surveillance**. Il se trouvait dans le chalet d'esthétique de Nadia au moment
de la mesure de 11h02, ce qui explique aussi la chute de 15 dB du point 10.5.

**Cause identifiée, certaine : le renommage du réseau Wi-Fi a supprimé le nom
`Freebox-79B748`, que tous les objets connectés avaient en mémoire.**

Scan des noms diffusés à 11h30 :

```
Freebox-79B748-5G      <-- seul nom du foyer encore diffusé
Freebox-19EE5C_2GEXT   <-- voisin
Freebox-19EE5C_5GEXT   <-- voisin
Freebox-8D0605         <-- voisin
Freebox-AFB36B         <-- voisin
Home                   <-- voisin
Livebox-A3C0           <-- voisin
Livebox-C980           <-- voisin
```

Le nom `Freebox-79B748` sans suffixe **a disparu**. Il n'est plus diffusé par
aucune antenne.

### 11.2 Pourquoi cela coupe tout

Une caméra, un appareil LPG, une prise connectée n'ont ni écran ni clavier.
Le nom du réseau et le mot de passe y sont enregistrés une fois, à
l'installation. Quand le nom change, ces appareils **cherchent indéfiniment un
réseau qui n'existe plus**. Ils ne peuvent pas découvrir le nouveau nom tout
seuls, il faut les reconfigurer un par un.

C'est exactement ce que la procédure du 27 novembre cherchait à éviter en
spécifiant, au point 1 :

| Bande | Nom à donner |
|---|---|
| 2,4 GHz | `Freebox-79B748` **(inchangé)** |
| 5 GHz | `Freebox-79B748-5G` |

Le renommage a porté sur le nom unifié, donc sur les deux bandes à la fois.
La consigne « inchangé » sur le 2,4 GHz n'a pas pu être respectée, puisque
l'interface ne proposait qu'un seul champ.

**Responsabilité : la procédure était juste mais incomplète. Elle n'a pas
averti que renommer la bande 2,4 GHz déconnecterait tous les objets
connectés, et elle n'a pas fait vérifier au préalable que l'option de
dissociation des bandes existait bien.**

### 11.3 Balayage du réseau local, 11h30

Cinq appareils seulement répondent, passerelle comprise :

| Adresse IP | Adresse matérielle | Lecture |
|---|---|---|
| 192.168.1.112 | `dc:00:b0:57:74:d4` | préfixe non Free, même famille que le répéteur |
| 192.168.1.130 | `7e:cb:cb:80:79:fc` | adresse aléatoire, téléphone ou tablette |
| 192.168.1.157 | `8e:b7:45:61:b4:72` | adresse aléatoire, téléphone ou tablette |
| 192.168.1.158 | `94:f6:d6:11:77:84` | le MacBook |
| 192.168.1.165 | `38:07:16:b5:8d:4f` | appareil Free |
| 192.168.1.254 | `38:07:16:79:b7:48` | la Freebox |

Pour comparaison, le 6 décembre, des appareils répondaient en `.56`, `.62` et
`.183`. **Ils ont tous disparu.** Caméras, appareil LPG et prises connectées
sont hors réseau.

### 11.4 RÉPARATION, à faire maintenant

**Une seule action, et tout revient tout seul.**

1. Depuis le MacBook, qui fonctionne encore, ouvrir `http://192.168.1.254`
2. Section **Wi-Fi**, champ du nom de réseau
3. Remettre **exactement** :

```
Freebox-79B748
```

Respecter la casse au caractère près : `F` majuscule, tiret, `B` majuscule,
`748`. Un seul caractère différent et rien ne se reconnecte.

4. **Ne pas toucher au mot de passe.** S'il a été modifié, le remettre à
   l'identique lui aussi.
5. Enregistrer, puis **attendre 5 à 10 minutes sans rien faire**. Les objets
   connectés réessaient en boucle, ils se raccrocheront d'eux-mêmes dès que le
   nom réapparaîtra. Aucune reconfiguration n'est nécessaire.

Contrôle de réussite : les caméras reviennent dans leur application, et un
nouveau balayage du réseau local fait réapparaître les adresses `.56`, `.62`
et `.183`.

### 11.5 Ne rien tenter d'autre avant que tout soit revenu

Priorité absolue à l'appareil LPG de Nadia et aux caméras. Tant que le réseau
n'est pas rétabli :

- ne pas débrancher le répéteur
- ne pas toucher aux canaux ni aux puissances d'émission
- ne pas réessayer de séparer les bandes

### 11.6 La bonne méthode pour séparer les bandes, plus tard

Ce qui a manqué, et qui conditionne toute nouvelle tentative :

1. **Vérifier d'abord que l'option de dissociation existe.** S'il n'y a qu'un
   seul champ de nom pour les deux bandes, la séparation est impossible sur
   cette Freebox. Il faut alors s'arrêter là et passer au câble Ethernet.
2. **Ne jamais modifier le nom de la bande 2,4 GHz.** C'est celle qui porte
   les objets connectés. Seule la bande 5 GHz se renomme.
3. **Inventorier les objets connectés avant toute modification**, pour savoir
   ce qui tombera en cas d'erreur : caméras, appareil LPG, prises, thermostat,
   sonnette, balance, robot.
4. **Opérer en journée creuse**, jamais avant une séance cliente à l'institut.

### 11.7 Conclusion du dossier

Quatre tentatives d'amélioration par le Wi-Fi, quatre résultats dégradés, et
une coupure des objets connectés. Le Wi-Fi de ce foyer est trop contraint pour
être optimisé par réglages : six antennes, un nom unique non dissociable, un
répéteur générique qui recapte les clients, et un parc d'objets connectés qui
interdit de toucher au nom du 2,4 GHz.

**La conclusion du 27 novembre tient, et elle est maintenant la seule voie
sûre : câbler en Ethernet les postes où le débit compte, et remplacer le
répéteur par une infrastructure câblée pour desservir l'institut et la tiny
house.** Voir `couverture-tiny-house-chiffrage.md`.

---

## 12. Rétablissement confirmé, 8 décembre 2026, 12h38

### 12.1 Le nom est revenu, le réseau aussi

Noms diffusés après correction : `Freebox-79B748` est de retour, et c'est le
seul nom du foyer. Le nom `-5G` a disparu.

**Balayage du réseau local : 17 appareils répondent, contre 5 pendant
l'incident.**

| Adresse IP | Adresse matérielle | Port 80 | Lecture probable |
|---|---|---|---|
| 192.168.1.24 | `14:14:16:5b:2d:cb` | non | objet connecté |
| 192.168.1.35 | `3c:0b:59:c0:ce:a5` | non | objet connecté |
| 192.168.1.56 | `86:7c:75:14:44:1e` | - | adresse aléatoire, mobile |
| 192.168.1.62 | `76:76:35:8f:2d:85` | - | adresse aléatoire, mobile |
| **192.168.1.64** | **`ec:b9:31:5a:64:53`** | **oui** | **caméra** |
| 192.168.1.66 | `14:14:16:06:80:8e` | non | objet connecté |
| 192.168.1.88 | `48:e1:e9:2c:0d:f5` | oui | équipement à interface web |
| 192.168.1.112 | `dc:00:b0:57:74:d4` | non | famille du répéteur générique |
| 192.168.1.122 | `c0:21:0d:de:87:6e` | non | objet connecté |
| 192.168.1.146 | `1a:42:a7:ff:13:c2` | - | adresse aléatoire, mobile |
| **192.168.1.154** | **`ec:b9:31:ad:d2:c1`** | **oui** | **caméra** |
| **192.168.1.155** | **`ec:b9:31:ad:cc:5c`** | **oui** | **caméra** |
| **192.168.1.156** | **`ec:b9:31:5a:64:58`** | **oui** | **caméra** |
| 192.168.1.158 | `94:f6:d6:11:77:84` | - | le MacBook |
| 192.168.1.162 | `84:f3:eb:b7:fa:86` | non | objet connecté |
| 192.168.1.165 | `38:07:16:b5:8d:4f` | non | appareil Free |
| 192.168.1.254 | `38:07:16:79:b7:48` | - | la Freebox |

**Quatre appareils partagent le préfixe `ec:b9:31` et répondent tous sur le
port 80.** C'est la signature d'un jeu de quatre caméras de même marque. Elles
sont donc bien revenues sur le réseau.

Les adresses `.56` et `.62`, absentes pendant l'incident, sont de retour.

### 12.2 Mesures depuis le chalet d'esthétique de Nadia

Philippe se trouvait dans le chalet pendant cette mesure. **C'est la première
mesure jamais effectuée depuis l'institut**, elle répond à l'étape 4 du plan
révisé du 27 novembre.

| Indicateur | Valeur |
|---|---|
| Réseau, bande, canal | `Freebox-79B748`, 5 GHz, canal 40, 80 MHz |
| Émetteur | `3a:07:16:f2:b1:a4`, appareil Free |
| Signal / bruit | -70 dBm / -95 dBm, marge 25 dB |
| Flux spatiaux | 1 |
| Débit radio négocié | 293 Mbps, plafond 867 |
| **Latence passerelle** | **4,2 ms moy., 5,9 ms max, écart-type 0,66 ms** |
| **Débit local, 5 passes** | **91,6 à 107,3 Mbit/s** |
| Débit descendant Internet | 104,5 Mbps |
| Débit montant Internet | 53,5 Mbps |
| Réactivité montante | 250 RPM, Medium |
| Réactivité descendante | 177 RPM, Low |

### 12.3 Lecture, et elle est encourageante

**C'est le meilleur relevé local de toute la série**, et il vient du chalet,
pas de la maison :

| Date et lieu | Débit local | Latence passerelle |
|---|---|---|
| 6 déc., maison | 37 à 43,5 Mbit/s | 7,1 ms, max 12,7 |
| 8 déc. 10h20, maison | 20,5 à 49,1 Mbit/s | 27,2 ms, max 144,6 |
| 8 déc. 11h02, chalet, incident | 12,7 à 18,8 Mbit/s | 12,0 ms, max 32,0 |
| **8 déc. 12h38, chalet** | **91,6 à 107,3 Mbit/s** | **4,2 ms, max 5,9** |

La latence de 4,2 ms avec un écart-type de 0,66 ms est excellente et très
stable. L'émetteur `3a:07:16:f2:b1:a4` dessert donc correctement le chalet et
dispose d'une bonne liaison vers la box.

### 12.4 Nuance importante avant de conclure sur l'institut

**Ce bon résultat ne garantit pas que l'appareil LPG de Nadia soit bien
desservi.** Trois raisons :

1. La mesure est faite par un MacBook en **5 GHz, 80 MHz, deux antennes**. Un
   appareil professionnel de ce type est souvent **2,4 GHz uniquement, avec une
   seule antenne**. Il ne verra ni le canal 40 ni la largeur de 80 MHz.
2. Les niveaux 2,4 GHz relevés depuis le chalet sont de **-66 et -70 dBm**,
   nettement moins bons que ce dont bénéficie le Mac.
3. L'appareil LPG passe vraisemblablement toujours par **l'ancien répéteur
   générique**, avec les défauts listés le 27 novembre.

**À faire pour trancher :** relever, dans Freebox OS, à quel émetteur
l'appareil LPG est rattaché, et vérifier la date et l'heure affichées par
l'appareil, point resté en suspens depuis le 27 novembre.

### 12.5 État du dossier

**Incident clos.** Réseau rétabli, caméras revenues, aucune reconfiguration
d'objet connecté n'a été nécessaire.

Reste au programme, sans urgence et jamais avant une séance cliente :

1. Vérifier le rattachement et l'horloge de l'appareil LPG
2. Désactiver « Steering Wi-Fi » dans Freebox OS, puis renommer **uniquement**
   la bande 5 GHz, en laissant `Freebox-79B748` intact sur le 2,4 GHz
3. Câbler le poste de travail principal en Ethernet
4. Reprendre `couverture-tiny-house-chiffrage.md` pour remplacer le répéteur

---

## 13. Correction et architecture réelle de l'institut, 8 décembre 2026

### 13.1 Correction : deux caméras, pas quatre

Philippe confirme ne posséder **qu'un jeu de deux caméras**.

L'inférence du point 12.1, qui concluait à quatre caméras à partir des quatre
adresses de préfixe `ec:b9:31` répondant sur le port 80, est **fausse**. Quatre
appareils partagent bien ce préfixe constructeur, mais deux seulement sont des
caméras. Les deux autres sont d'autres équipements de la même marque, à
identifier.

Un préfixe constructeur commun indique un fabricant commun, pas une fonction
commune. Le tableau du point 12.1 doit être lu avec cette réserve.

### 13.2 L'architecture de l'appareil LPG, enfin documentée

Information fournie par Philippe, elle change la nature du risque :

- L'appareil est un **Cellu M6 Alliance**.
- Il **ne fonctionne pas de manière autonome**. Il tire sa ressource d'une
  **tablette Samsung Galaxy Tab A8 SM-X200**.
- La tablette héberge **le fichier clients**, qui permet à Nadia de délivrer
  des soins personnalisés.
- **Les deux appareils sont sur le Wi-Fi** et doivent se trouver mutuellement.
- Si l'appareil LPG ne trouve pas la tablette, Nadia ne peut pas travailler.

### 13.3 Ce que cela change à toute l'analyse précédente

**La dépendance n'est pas Internet, c'est une liaison locale entre deux
appareils.** Le 27 novembre, le risque avait été formulé en termes d'accès
Internet : mises à jour, validation de droits, télémaintenance. C'était
incomplet.

Conséquences, et elles vont dans les deux sens :

**Bonne nouvelle.** Une coupure Internet n'empêche pas Nadia de travailler,
tant que l'appareil LPG et la tablette continuent de se voir sur le réseau
local. Le risque est moins lié à la qualité du débit qu'on ne le croyait.

**Mauvaise nouvelle.** **Toute modification réseau qui sépare ces deux
appareils interrompt immédiatement son activité**, même avec une connexion
Internet parfaite. Quatre scénarios cassent la liaison :

1. **Sous-réseaux différents.** Si l'un passe derrière l'ancien répéteur en
   mode routeur, en `192.168.10.x`, et l'autre reste en `192.168.1.x`, ils ne
   se voient plus. C'est le piège le plus probable.
2. **Réseau invité.** Un Wi-Fi invité isole les clients entre eux par
   conception. Y mettre l'un des deux casse tout. La recommandation du point 6
   de `procedure-freebox.md`, créer un réseau invités, **ne doit jamais
   s'appliquer à ces deux appareils**.
3. **Changement d'adresse IP de la tablette.** Si le Cellu M6 pointe vers une
   adresse saisie à la main et que la tablette en change au redémarrage, la
   liaison casse sans prévenir et sans message clair.
4. **Changement de nom de réseau.** Démontré en conditions réelles le
   8 décembre, voir section 11.

### 13.4 Révision du critère de retrait du répéteur

Le critère posé le 27 novembre était : « ne retirer le répéteur qu'après avoir
vérifié que l'institut est desservi ». Il est insuffisant.

**Le critère correct est : l'appareil Cellu M6 et la tablette Galaxy Tab A8
doivent être sur le même sous-réseau, sans isolation entre clients, et se
voir mutuellement.** Avoir du signal et de l'Internet à l'institut ne suffit
pas.

### 13.5 L'action préventive la plus rentable

**Réserver une adresse IP fixe pour la tablette** dans Freebox OS, section
DHCP, par son adresse matérielle.

Condition préalable : **désactiver la MAC aléatoire sur la tablette**, dans
les détails du réseau Wi-Fi, rubrique « Type d'adresse MAC », à passer sur
« MAC du téléphone » ou équivalent. Avec la MAC aléatoire active, la tablette
change d'identité à chaque reconnexion, la Freebox lui attribue une nouvelle
adresse, et aucune réservation n'est possible.

Cette seule action supprime le scénario 3 du point 13.3, qui est le plus
insidieux, parce qu'il survient sans qu'on ait rien touché.

### 13.6 Informations demandées à Philippe

Déposées dans `context/import/reseau-institut/`, voir le README de ce dossier.

La question la plus déterminante, à poser avant toutes les autres :
**comment le Cellu M6 désigne-t-il la tablette ?** Par adresse IP saisie à la
main, par nom, ou par détection automatique. La réponse conditionne toute la
suite :

- **Par IP saisie à la main** : la réservation DHCP du point 13.5 devient
  indispensable.
- **Par détection automatique**, type mDNS ou diffusion UDP : les deux
  appareils doivent impérativement rester sur le même sous-réseau et le même
  point d'accès, car ce type de découverte ne traverse ni les routeurs ni
  l'isolation de clients.

### 13.7 Relevé partiel du 8 décembre, 13h03

Deux appareils répondent sur le port 62078, `192.168.1.56` et `192.168.1.62`.
Ce port est celui de la synchronisation Apple, ce sont donc des iPhone ou des
iPad, pas la tablette Samsung.

Services mDNS visibles : `_fbx-api` pour la Freebox, `_airdrop` et
`_companion-link` pour les appareils Apple, `_matter` pour de la domotique.
**Aucun service annoncé par la tablette ni par le Cellu M6.**

Deux lectures possibles, à départager : soit la tablette était éteinte au
moment du relevé, soit elle n'annonce aucun service mDNS, ce qui orienterait
vers une liaison par adresse IP saisie à la main.

### 13.8 Balayage de ports complet, 8 décembre 2026, 13h05

Sondage des 15 appareils présents sur les ports 21, 22, 23, 139, 445, 1935,
5000, 5555, 8080, 8888, 9000 et 62078.

**Résultat : seuls `192.168.1.56` et `192.168.1.62` répondent, sur le port
62078 uniquement**, celui de la synchronisation Apple.

Deux absences notables :

- **Aucun appareil ne répond sur le port 5555**, celui du débogage Android.
  Attendu, il est désactivé par défaut, donc cela n'exclut rien.
- **Aucun appareil n'expose de service de partage de fichiers** : ni SMB sur
  445 ou 139, ni FTP sur 21, ni serveur web sur 8080 ou 9000.

Conjugué à l'absence totale d'annonce mDNS relevée au point 13.7, cela rend
l'hypothèse suivante nettement plus probable : **ni la tablette Galaxy Tab A8
ni le Cellu M6 n'étaient présents sur le réseau à 13h05.**

L'alternative, une tablette présente mais totalement silencieuse, supposerait
qu'elle n'expose ni service de découverte ni port d'écoute, ce qui est
difficilement compatible avec le fait qu'un autre appareil doive venir y
chercher un fichier clients.

**À vérifier en priorité : les deux appareils étaient-ils allumés à 13h05 ?**
Si oui, le diagnostic devient beaucoup plus sérieux et il faut comprendre
pourquoi ils sont invisibles alors que les caméras, elles, sont revenues.

Ce point est à trancher avant toute autre action sur le réseau.

---

## 14. Captures des appareils LPG, 8 décembre 2026, 12h44

Sept photos fournies par Philippe, déplacées dans
`context/import/reseau-institut/`.

### 14.1 CORRECTION du point 13.8

**L'affirmation du point 13.8, selon laquelle ni la tablette ni le Cellu M6
n'étaient présents sur le réseau, est fausse.**

L'écran IHM de la machine affiche :

```
Wlan0 MAC Address  : C0:21:0D:DE:87:6E
Private IP Address : 192.168.1.122
```

Or le balayage de 12h38 avait bien relevé `192.168.1.122 at c0:21:0d:de:87:6e`.
**L'appareil était là, je l'avais classé en « objet connecté » faute de savoir
l'identifier.** L'absence de port d'écoute et d'annonce mDNS ne signifiait pas
l'absence de l'appareil, seulement qu'il ne publie aucun service. Mon
raisonnement par élimination était mauvais.

### 14.2 Architecture réelle, trois équipements et non deux

| Équipement | Identifiants | Réseau |
|---|---|---|
| **Machine Cellu M6 Alliance** | Type `Alliance`, série `ALLSI1004146`, part `102297800`, Device Id `68b60e03-1028-4a3f-8358-fba84b7e0fce` | via son IHM |
| **HmiTablet**, écran intégré à la machine | Type `HmiTablet`, série `HTI100088`, part `102217800`, Device Id `f7f09759-da63-4db2-b370-2e6a82655b6c` | **MAC `C0:21:0D:DE:87:6E`, IP `192.168.1.122`** |
| **Galaxy Tab A8 SM-X200**, tablette séparée | série `R9YT901HYSF`, porte le fichier clients | **probablement `192.168.1.146`, MAC `1a:42:a7:ff:13:c2`** |

Logiciel de la machine : application principale **3.9.4**, système 1.0.4,
marque `Cellu M6 Alliance Premium`, Identity Group `Customer`.

Compteurs : `Machine Usage 1481 h 05`, `Alliance80 Usage 205 h 23`,
`Ergolift Usage 1 h 35`.

L'écran d'accueil de la machine propose **« SÉANCE PERSONNALISÉE »** et
**« SÉANCE INVITÉ »**. C'est la séance personnalisée qui exige le fichier
clients, et donc la Galaxy Tab. La séance invité fonctionne sans.

La Galaxy Tab affichait bien la liste clients à 12h45, application LPG, écran
ACCUEIL avec recherche client. Batterie à 29 %.

### 14.3 Bonne nouvelle : les horloges sont justes

Machine à **12h44**, Galaxy Tab à **12h45**, heures réelles au moment des
photos.

**Cela clôt l'inquiétude ouverte le 27 novembre** sur une horloge bloquée au
1er janvier 1970, qui aurait fait échouer les connexions sécurisées. Le
problème existait sur l'ancien répéteur, il ne s'est pas propagé aux appareils
LPG.

### 14.4 Le vrai défaut mesuré : la liaison Wi-Fi de l'IHM est mauvaise

Ping vers `192.168.1.122`, l'écran intégré de la machine, depuis le chalet :

| Indicateur | HmiTablet `.122` | MacBook, même lieu, même instant |
|---|---|---|
| Perte de paquets | 0 % | 0 % |
| Latence moyenne | **36,3 ms** | 4,2 ms |
| Latence maximale | **146,5 ms** | 5,9 ms |
| Écart-type | **55,1 ms** | 0,66 ms |

**L'écran de la machine met neuf fois plus de temps à répondre que mon poste
de mesure, au même endroit et au même moment, et son écart-type de 55 ms
traduit une instabilité majeure.**

C'est le premier défaut concret et mesuré sur la chaîne LPG. Un équipement qui
doit interroger une ressource distante avec des pointes à 146 ms et une
latence qui varie du simple au vingtuple est exposé aux délais d'attente
dépassés.

### 14.5 La Galaxy Tab ne répond plus, et son adresse est aléatoire

`192.168.1.146` figure dans la table ARP mais **ne répond plus au ping à
13h30**. Explication la plus probable : Android a mis la tablette en veille
profonde, elle était à 29 % de batterie. Ce n'est pas alarmant en soi.

En revanche, son adresse matérielle `1a:42:a7:ff:13:c2` est une **adresse
aléatoire**, le deuxième caractère `a` portant le bit d'administration locale.
Conséquence directe : **la tablette change d'identité à chaque reconnexion, la
Freebox lui attribue une nouvelle adresse IP, et aucune réservation DHCP n'est
possible en l'état.**

### 14.6 Hypothèse à réviser : la liaison passe peut-être par le cloud LPG

Le point 13.3 affirmait que la dépendance était purement locale. **Un élément
des captures le contredit : l'écran IHM affiche sa propre adresse IP publique,
`[masquée]`.**

Un appareil ne connaît pas son adresse publique tout seul. Il l'apprend d'un
serveur distant qui la lui renvoie. S'ajoutent un `Identity OwnerId`, un
`Identity Group: Customer` et une icône de nuage dans la barre d'état de la
machine.

**La machine dialogue donc bien avec une infrastructure LPG distante.** Deux
architectures restent possibles, et elles appellent des correctifs opposés :

| Hypothèse | Si vraie | Correctif prioritaire |
|---|---|---|
| **A, liaison locale directe** | machine et Galaxy Tab se trouvent sur le réseau local | même sous-réseau, pas d'isolation, IP fixe pour la tablette |
| **B, synchronisation par le cloud LPG** | les deux passent par les serveurs LPG | qualité et stabilité de l'accès Internet des deux appareils |

**Ce qui est vrai dans les deux cas** : la liaison Wi-Fi de l'IHM, mesurée au
point 14.4, est mauvaise et doit être corrigée. C'est l'action à mener en
premier, sans attendre de trancher entre A et B.

### 14.7 Comment trancher entre A et B

Le plus simple est de le demander au support LPG, en citant le numéro de série
`ALLSI1004146` et la version applicative `3.9.4` : la séance personnalisée
exige-t-elle une connexion Internet, ou la machine et la tablette se
synchronisent-elles en local ?

Le test par coupure Internet trancherait aussi, mais il interromprait les
caméras et le reste du foyer. À ne faire qu'en dernier recours.

### 14.8 Actions, par ordre

1. **Identifier à quel émetteur l'IHM `192.168.1.122` est rattachée**, dans
   Freebox OS. Objectif : la faire passer sur la Freebox ou sur un émetteur
   Free, et non sur l'ancien répéteur générique. C'est la cause la plus
   probable des 146 ms de pointe.
2. **Désactiver la MAC aléatoire sur la Galaxy Tab A8**, puis **réserver son
   adresse IP** dans le DHCP de la Freebox. Supprime le risque de changement
   d'adresse silencieux.
3. **Poser la question à LPG** pour trancher entre les hypothèses A et B.
4. Ne rien modifier d'autre sur le réseau avant d'avoir ces réponses.

---

## 15. Réponse par l'API Freebox, 8 décembre 2026

Accès API obtenu, jeton applicatif `fr.jarvis.workspace` validé sur la façade
de la Freebox. Jeton stocké dans `.env`, déclaré sans valeur dans
`.env.example`, révocable dans Freebox OS, section Gestion des accès.

### 15.1 RÉPONSE : à quel émetteur est rattaché le `.122`

**L'IHM de la machine LPG est rattachée au « Repeteur Wifi Freebox ».**

| Paramètre | Valeur |
|---|---|
| Appareil | `192.168.1.122`, MAC `C0:21:0D:DE:87:6E` |
| Nom réseau | `android-f7ccdd3c910f9e33` |
| Fabricant de la puce | Shenzhen Rf-Link Technology |
| Client DHCP | `dhcpcd-5.5.6`, version ancienne |
| **Émetteur** | **Repeteur Wifi Freebox, MAC `38:07:16:B5:8D:4F`, soit `192.168.1.165`** |
| Type | `repeater`, uid 2 |
| **Bande** | **2,4 GHz** |
| **Norme** | **802.11n** |
| BSSID | `3A:07:16:F2:B1:A0` |
| Signal | **-64 dBm** |
| Débit physique | 260 Mbps en émission, 722 en réception |
| Durée de session | 7 860 s, soit 2 h 11 |

### 15.2 Trois corrections à mes analyses précédentes

**Correction 1. Le préfixe `DC:00:B0` est bien du matériel Freebox.**
Aux points 10.2 et 11, j'ai affirmé que `dc:00:b0:90:28:28` n'était pas du
matériel Free et qu'il s'agissait « selon toute vraisemblance de l'ancien
boîtier d'entrée de gamme ». **C'est faux.** L'API identifie
`DC:00:B0:57:74:D4` comme `Repeteur Wifi Freebox #2`, fabricant `Freebox Sas`,
type `freebox_wifi`. Freebox Sas utilise plusieurs préfixes constructeurs, pas
seulement `38:07:16`. Mon raisonnement sur le préfixe était invalide.

Philippe possède donc **deux répéteurs Wi-Fi Freebox officiels**, et l'ancien
boîtier générique du 27 novembre n'apparaît plus dans la liste des appareils
actifs.

**Correction 2. Les appareils `EC:B9:31` sont des prises connectées TP-Link,
pas des caméras.** L'API les identifie comme `P110M` et `P410M`, fabricant
`TP-Link Systems Inc.`.

**Les deux caméras sont des Reolink**, préfixe `14:14:16`, fabricant
`Hui Zhou Gaoshengda` :

| IP | MAC | Émetteur | Bande | Signal |
|---|---|---|---|---|
| 192.168.1.24 | `14:14:16:5B:2D:CB` | répéteur uid 2 | 5 GHz, ax | -64 dBm |
| 192.168.1.66 | `14:14:16:06:80:8E` | répéteur uid 2 | 2,4 GHz, ax | -50 dBm |

Exactement deux, conformément à ce que Philippe indiquait. Mon inférence des
points 12.1 et 13.1 était fausse deux fois.

**Correction 3. Le Freebox Player POP n'est pas un émetteur.** Au point 5.1 du
bilan et en section 7, j'avançais que le Player était devenu répéteur. **Faux.**
L'API le montre en `192.168.1.183`, **client** du répéteur uid 2, en 5 GHz
802.11ac à -69 dBm.

Les six antennes observées s'expliquent simplement : **la Freebox plus deux
répéteurs Freebox, chacun diffusant en 2,4 et en 5 GHz.**

### 15.3 Répartition réelle de la charge

| Émetteur | Type | Clients |
|---|---|---|
| `38:07:16:79:B7:48`, la Freebox | gateway | **6** |
| `38:07:16:B5:8D:4F`, Repeteur Wifi Freebox, `.165` | repeater uid 2 | **9** |
| `DC:00:B0:57:74:D4`, Repeteur Wifi Freebox #2, `.112` | repeater uid 1 | **2** |

**Les 9 clients du répéteur uid 2 :**

| IP | Appareil | Bande | Signal |
|---|---|---|---|
| 192.168.1.24 | **Caméra Reolink** | 5 GHz ax | -64 dBm |
| 192.168.1.64 | Prise TP-Link P410M | 2,4 GHz n | -26 dBm |
| 192.168.1.66 | **Caméra Reolink** | 2,4 GHz ax | -50 dBm |
| 192.168.1.67 | Redmi Note 11 Pro 5G | 5 GHz ac | -73 dBm |
| **192.168.1.122** | **IHM machine LPG** | **2,4 GHz n** | **-64 dBm** |
| 192.168.1.155 | Prise TP-Link P110M | 2,4 GHz n | -60 dBm |
| 192.168.1.162 | Module Espressif | 2,4 GHz g | -53 dBm |
| **192.168.1.183** | **Freebox Player POP** | **5 GHz ac** | **-69 dBm** |
| **192.168.1.185** | **Galaxy Tab A8** | **5 GHz ac** | **-72 dBm** |

### 15.4 La cause des 36 ms de latence est là

**Un seul répéteur porte les deux appareils LPG, les deux caméras et le
Freebox Player POP.**

Un répéteur partage son temps d'antenne entre sa liaison vers la box et tous
ses clients. Or trois de ses clients sont des gros consommateurs continus :

- **le Freebox Player POP**, qui diffuse la télévision
- **les deux caméras Reolink**, qui remontent du flux vidéo en permanence

L'IHM de la machine LPG se bat pour son temps de parole contre de la vidéo.
D'où les 36,3 ms de moyenne, les pointes à 146,5 ms et l'écart-type de 55 ms
mesurés au point 14.4.

Pendant ce temps, **la Freebox n'a que 6 clients et le répéteur #2 n'en a que
2.** La charge est très mal répartie.

### 15.5 La chaîne LPG, enfin localisée

| Appareil | IP | Émetteur | Bande | Signal |
|---|---|---|---|---|
| IHM de la machine | `.122` | répéteur uid 2 | 2,4 GHz, n | -64 dBm |
| Galaxy Tab A8 | `.185` | répéteur uid 2 | 5 GHz, ac | -72 dBm |

**Bonne nouvelle : les deux sont sur le même répéteur et le même sous-réseau.**
Rien ne les empêche de se voir. Le scénario de séparation redouté au point
13.3 ne s'est pas produit.

**Confirmation du risque d'adresse :** la Galaxy Tab A8 a l'adresse
`26:1E:69:4A:A7:34`, dont le second caractère `6` porte le bit
d'administration locale. **Son adresse est bien aléatoire**, son IP peut donc
changer sans prévenir.

Noté au passage : une **seconde tablette Samsung**, `Galaxy-Tab-A-2016` en
`192.168.1.36`, est connectée directement à la Freebox.

### 15.6 Actions, révisées et classées par rendement

**1. Câbler le Freebox Player POP en Ethernet.** C'est la meilleure action de
toute la liste. Elle retire d'un coup le plus gros consommateur de temps
d'antenne du répéteur qui porte la chaîne LPG, sans rien dégrader ailleurs,
puisque le Player est de toute façon près du téléviseur.

**2. Déplacer les deux caméras Reolink** vers la Freebox ou vers le répéteur
#2, qui n'a que 2 clients. La caméra `.66` est à -50 dBm, elle a de la marge
pour changer d'émetteur.

**3. Sur la Galaxy Tab A8**, désactiver l'adresse MAC aléatoire, puis réserver
son IP dans le DHCP de la Freebox.

**4. Ne pas espérer mieux de l'IHM de la machine.** Puce Shenzhen Rf-Link,
802.11n, 2,4 GHz, client DHCP `dhcpcd-5.5.6`. C'est un matériel ancien et
limité, il ne passera ni en 5 GHz ni en Wi-Fi 6. La seule marge de progrès est
de **réduire la concurrence autour de lui**, ce que font les actions 1 et 2.

**5. Reposer la question à LPG** sur l'architecture, hypothèse A locale contre
hypothèse B cloud, voir point 14.7. Toujours ouverte.

---

## 16. Recommandations retirées et corrigées, 8 décembre 2026

### 16.1 Retrait de la recommandation sur les caméras

La recommandation 2 du point 15.6, « déplacer les deux caméras Reolink », est
**retirée**.

Deux défauts :

1. **Formulation ambiguë.** « Déplacer » se lit comme un déplacement physique.
   L'intention était un rattachement à un autre point d'accès. Les caméras sont
   placées de façon réfléchie, elles couvrent le passage des clientes de Nadia
   et l'entrée de la tiny house, et elles fonctionnent parfaitement.
2. **Recommandation faible sur le fond.** Avec un nom de réseau unique partagé
   par les trois émetteurs, on **ne peut pas assigner un client à un point
   d'accès donné**. L'action n'était donc pas réalisable telle qu'écrite.

**Principe retenu pour la suite : aucune proposition touchant aux caméras.
Elles sont bien placées, elles fonctionnent, elles sortent du périmètre.**

### 16.2 Correction sur l'adresse MAC aléatoire, en faveur de l'action

La recommandation 3 du point 15.6 demandait de désactiver la MAC aléatoire de
la Galaxy Tab A8. **C'était inutile, et fondé sur une erreur de ma part.**

Android utilise par défaut une **randomisation persistante par réseau**.
L'adresse `26:1E:69:4A:A7:34` est tirée une fois pour le réseau
`Freebox-79B748`, puis **réutilisée à l'identique à chaque reconnexion**. Elle
ne change que dans deux cas : si le réseau est oublié puis rajouté, ou **si le
nom du réseau change**.

Conséquences :

- **La réservation DHCP fonctionne directement sur l'adresse aléatoire.** Il
  n'y a rien à modifier sur la tablette, qui est un équipement professionnel
  hors du périmètre de Philippe. **Tout se fait côté Freebox.**
- **Une nouvelle raison de ne jamais renommer le réseau** : un changement de
  nom régénérerait cette adresse et casserait la réservation. À ajouter aux
  raisons de la section 11.

### 16.3 Information apportée par Philippe sur l'implantation

- Le **Repeteur Wifi Freebox #2**, `192.168.1.112`, est **dans la tiny house,
  à proximité du téléviseur, et à 3 mètres d'une des deux caméras**.
- Les caméras couvrent le passage des clientes de Nadia et l'entrée de la tiny
  house.

**Observation, sans recommandation associée :** la caméra située à 3 mètres du
répéteur #2 est rattachée au répéteur #1, à -50 dBm. À 3 mètres du répéteur #2
elle verrait plutôt -30 dBm. C'est un cas de client collant, conséquence
directe du nom de réseau unique. Aucune action proposée sur ce point.

Le répéteur #2 ne porte aujourd'hui que **deux prises connectées**,
`192.168.1.156` et `192.168.1.88`.

### 16.4 Liste d'actions, réduite à ce qui est réalisable

| # | Action | Périmètre | Effet attendu |
|---|---|---|---|
| 1 | **Câbler le Freebox Player POP en Ethernet** | à confirmer selon son emplacement | retire le plus gros consommateur de temps d'antenne du répéteur #1 |
| 2 | **Réserver l'IP de l'IHM LPG `.122`** sur `C0:21:0D:DE:87:6E` | Freebox seule | adresse stable |
| 3 | **Réserver l'IP de la Galaxy Tab `.185`** sur `26:1E:69:4A:A7:34` | Freebox seule | adresse stable, sans toucher à la tablette |
| 4 | **Interroger LPG** sur l'architecture, local ou cloud | support LPG | tranche les hypothèses A et B du point 14.7 |

Hors périmètre, définitivement : les caméras, les réglages internes de la
Galaxy Tab et de la machine LPG.

### 16.5 Ce qu'il me manque pour cesser de supposer

Plusieurs de mes conclusions se sont révélées fausses parce que je raisonnais
sans connaître l'implantation physique. Les données manquantes :

- où se trouve la **Freebox**
- où se trouve le **Repeteur Wifi Freebox #1**, `192.168.1.165`, celui qui
  porte 9 clients dont toute la chaîne LPG
- où se trouve le **Freebox Player POP**, `192.168.1.183`, et s'il existe une
  prise Ethernet atteignable à cet endroit

Cette dernière question conditionne entièrement l'action 1, qui est la seule
de la liste à promettre un gain mesurable sur la latence de la chaîne LPG.

---

## 17. Implantation physique et cause racine, 8 décembre 2026

### 17.1 Implantation déclarée par Philippe

| Équipement | Emplacement |
|---|---|
| **Freebox** | salon, **dans une armoire**, à 2 m du téléviseur |
| **Freebox Player POP** | salon, à côté du téléviseur, **à 2 m de la Freebox** |
| Répéteur A | **sur la terrasse, près de la box** |
| Répéteur B | **dans la tiny house, près du téléviseur**, à 3 m d'une caméra |
| Prise Ethernet au salon | **aucune pour l'instant** |

### 17.2 Identification des deux répéteurs, par déduction

| Répéteur | Identification | Raisonnement |
|---|---|---|
| `38:07:16:B5:8D:4F`, `.165`, uid 2, **9 clients** | **terrasse** | il porte le Player POP, qui est au salon à 2 m de la box, donc à quelques mètres de la terrasse |
| `DC:00:B0:57:74:D4`, `.112`, uid 1, **2 clients** | **tiny house** | la caméra située à 3 m de ce répéteur est rattachée à `.165` à -50 dBm ; si `.165` était le répéteur de la tiny, elle verrait plutôt -30 dBm |

### 17.3 CAUSE RACINE PROBABLE : la Freebox est enfermée

**Le Freebox Player POP est à 2 mètres de la Freebox, et il n'est pas connecté
à la Freebox. Il est connecté au répéteur de la terrasse, à -69 dBm.**

C'est l'anomalie la plus parlante de tout ce dossier.

Un appareil situé à 2 mètres d'une Freebox Ultra dégagée devrait la voir
**entre -30 et -35 dBm**. Pour qu'il lui préfère un répéteur à -69 dBm, il faut
que le signal de la Freebox à cet endroit soit **encore plus faible que -69
dBm**. Cela représente **plus de 35 dB d'atténuation sur 2 mètres**.

Un panneau de bois atténue 2 à 5 dB. **35 dB correspond à une enceinte
métallique ou doublée de métal.** L'armoire ne gêne pas la Freebox, elle
l'étouffe.

**Confirmation par les autres clients de la Freebox :**

| IP | Appareil | Signal |
|---|---|---|
| 192.168.1.35 | module Tuya | **-9 dBm** |
| 192.168.1.158 | le MacBook | -57 dBm |
| 192.168.1.154 | prise TP-Link | -60 dBm |
| 192.168.1.62 | appareil Apple | -60 dBm |
| 192.168.1.36 | Galaxy Tab A 2016 | -61 dBm |

Le module Tuya à **-9 dBm** est manifestement collé à la box, probablement
dans l'armoire. **Tous les autres s'effondrent d'un coup entre -57 et -61
dBm.** Il n'y a aucune valeur intermédiaire. C'est la signature d'une barrière
franchie, pas d'une décroissance avec la distance.

### 17.4 Ce que cela explique rétrospectivement

- **Pourquoi le répéteur de la terrasse porte 9 clients et la Freebox
  seulement 5 en Wi-Fi.** Les appareils fuient une box qu'ils entendent mal.
- **Pourquoi toute la chaîne LPG est sur un répéteur** plutôt que sur la box.
- **Pourquoi mes mesures du 6 et du 8 décembre tombaient systématiquement sur
  des répéteurs**, y compris quand j'étais dans la maison.
- **Pourquoi la latence vers la passerelle n'est jamais descendue sous 4 ms**
  alors qu'un lien direct donne 2 ms.

Le problème n'a jamais été le nom de réseau, ni le nombre d'antennes, ni le
choix d'un canal. **Le problème est que l'émetteur le plus puissant de la
maison est enfermé dans une armoire, et que tout le reste compense.**

### 17.5 Action 1, gratuite et immédiate : sortir la Freebox de l'armoire

Aucun achat, aucun réglage, aucun risque pour les caméras ni pour la chaîne
LPG. Il suffit de poser la Freebox à l'air libre, idéalement en hauteur et
dégagée.

Gain attendu : les appareils du salon et des pièces proches, **Player POP en
tête**, se rattachent à la box au lieu du répéteur de la terrasse. Celui-ci se
vide, et **il reste du temps d'antenne pour la chaîne LPG**, qui est la cible
de tout ce travail.

Protocole de contrôle : relever le rattachement et le signal des mêmes
appareils avant et après, via l'API déjà en place.

### 17.6 Action 2 : le câble du Player ne demande aucune prise murale

Philippe indique qu'il n'y a pas de prise Ethernet au salon. **Il n'en faut
pas.** La Freebox Ultra dispose de ports Ethernet, le Player POP aussi, et ils
sont **à 2 mètres l'un de l'autre**.

Un simple **cordon Ethernet catégorie 6 de 3 mètres, moins de 10 €**, branché
directement d'un port de la Freebox au Player, suffit. Pas de travaux, pas de
gaine, pas d'électricien.

Effet : le Player cesse de consommer du temps d'antenne sur le répéteur de la
terrasse, et sa qualité d'image devient indépendante du Wi-Fi.

### 17.7 Observation annexe : une carte 5 GHz est désactivée

La capture de Freebox OS montre, dans le panneau de gauche, une carte
**5 GHz 802.11be « Désactivée (économie d'énergie) »**, alors que les trois
autres sont actives. L'option **Éco Wi-Fi** prive donc la box de la moitié de
sa capacité 5 GHz.

À réexaminer une fois la Freebox sortie de l'armoire, pas avant : hors de
l'armoire, la capacité restante sera peut-être largement suffisante.

### 17.8 Liste d'actions mise à jour

| # | Action | Coût | Périmètre |
|---|---|---|---|
| **1** | **Sortir la Freebox de l'armoire** | **0 €** | Philippe seul |
| **2** | **Cordon Ethernet 3 m, Freebox vers Player POP** | **< 10 €** | Philippe seul |
| 3 | Réserver l'IP de l'IHM LPG `.122` sur `C0:21:0D:DE:87:6E` | 0 € | Freebox seule |
| 4 | Réserver l'IP de la Galaxy Tab `.185` sur `26:1E:69:4A:A7:34` | 0 € | Freebox seule |
| 5 | Accorder la permission « réglages » à l'application Jarvis dans Freebox OS, Gestion des accès | 0 € | permet de lire l'état des répéteurs et de leurs liaisons |
| 6 | Interroger LPG sur l'architecture, local ou cloud | 0 € | support LPG |

Hors périmètre, définitivement : les caméras, les réglages internes de la
Galaxy Tab et de la machine LPG.

---

## 18. Essai : Freebox sortie de l'armoire, 8 décembre 2026

Freebox sortie provisoirement de son armoire par Philippe. Relevé comparatif
par l'API, avant et après, sur les mêmes appareils.

Incident technique au passage : le jeton applicatif a été invalidé par la box
lors du déplacement, et une nouvelle autorisation a été nécessaire. Deux
défauts d'extraction ont aussi été corrigés, la Freebox échappant les `/` en
`\/` dans son JSON, ce qui corrompait à la fois le jeton et le challenge. Un
client Python remplace désormais l'extraction en shell.

### 18.1 Relevé comparatif

| IP | Appareil | Émetteur avant | Émetteur après | Signal après | Écart |
|---|---|---|---|---|---|
| .24 | Caméra Reolink | Rép. terrasse | Rép. terrasse | -63 dBm | +2 dB |
| .35 | Module Tuya | **Freebox** | **Freebox** | -15 dBm | **-6 dB** |
| .36 | Galaxy Tab A 2016 | **Freebox** | **Freebox** | -64 dBm | **-3 dB** |
| .62 | Appareil Apple | **Freebox** | **Freebox** | -60 dBm | 0 |
| .64 | Prise P410M | Rép. terrasse | Rép. terrasse | -26 dBm | 0 |
| .66 | Caméra Reolink | Rép. terrasse | Rép. terrasse | -50 dBm | 0 |
| .67 | Redmi Note 11 Pro | Rép. terrasse | Rép. terrasse | -64 dBm | +6 dB |
| .88 | Prise Meross | Rép. tiny | Rép. tiny | -66 dBm | -2 dB |
| **.122** | **IHM machine LPG** | Rép. terrasse | Rép. terrasse | **-59 dBm** | +6 dB |
| .154 | Prise P110M | **Freebox** | **Freebox** | -49 dBm | **+11 dB** |
| .155 | Prise P110M | Rép. terrasse | Rép. terrasse | -57 dBm | +2 dB |
| .156 | Prise P410M | Rép. tiny | Rép. tiny | -56 dBm | -1 dB |
| .158 | MacBook | **Freebox** | **Freebox** | -61 dBm | **-4 dB** |
| .162 | Module Espressif | Rép. terrasse | Rép. terrasse | -55 dBm | -2 dB |
| **.183** | **Freebox Player POP** | Rép. terrasse | Rép. terrasse | **-67 dBm** | +2 dB |
| .185 | Galaxy Tab A8 | Rép. terrasse | Rép. terrasse | -69 dBm | +2 dB |

Charge par émetteur : Freebox 7 clients, répéteur terrasse 10, répéteur tiny 2.

### 18.2 La box a bien bougé

Preuve : le module Tuya `.35`, appareil fixe qui était manifestement dans
l'armoire avec la box, **perd 6 dB**, de -9 à -15 dBm. La box s'est donc bien
éloignée de lui. Le déplacement est réel.

### 18.3 Mais l'hypothèse de l'armoire métallique est infirmée

**Si l'armoire avait constitué une barrière de 35 dB, tous les clients
éloignés de la Freebox auraient gagné 20 à 30 dB d'un coup.**

Ce n'est pas ce qui se produit :

| Client de la Freebox | Écart |
|---|---|
| .154, prise P110M | +11 dB |
| .62, appareil Apple | 0 |
| .36, Galaxy Tab A 2016 | -3 dB |
| .158, MacBook | -4 dB |

Un seul appareil gagne vraiment, trois ne gagnent rien ou perdent. **Ce n'est
pas la signature de la levée d'une barrière.** Mon raisonnement du point 17.3
était faux.

Réserve de méthode : le MacBook s'est déplacé entre les deux relevés, son
écart de -4 dB n'est donc pas interprétable. Les prises connectées et le
module Tuya, eux, sont fixes et constituent les seuls témoins fiables.

### 18.4 Aucun appareil n'a migré, et c'était prévisible

**Le Freebox Player POP est toujours sur le répéteur de la terrasse**, à
-67 dBm au lieu de -69, alors qu'il est à 2 mètres de la Freebox désormais
dégagée.

C'est normal : **un appareil déjà associé ne change pas de point d'accès tout
seul.** Il reste accroché tant que rien ne le force à se réassocier. Le relevé
ne pouvait donc pas montrer de migration, quelle que soit la qualité de la
nouvelle position de la box.

### 18.5 Il reste une explication possible, et un test pour la départager

Pourquoi le Player était-il sur un répéteur alors qu'il est à 2 m de la box ?
Deux hypothèses subsistent maintenant que l'armoire est écartée :

| Hypothèse | Description |
|---|---|
| **C** | Le Player a été associé au répéteur à un moment donné, et il y est resté par simple inertie, sans jamais réévaluer |
| **D** | Le maillage Freebox le dirige activement vers le répéteur, via la fonction Steering Wi-Fi |

**Test décisif, non destructif : couper puis rallumer l'alimentation du
Freebox Player POP.** À la remise sous tension, il refait un choix complet.

- S'il se rattache à la **Freebox**, l'hypothèse C est vraie, le problème était
  l'inertie, et la bonne pratique devient de redémarrer les appareils fixes
  après tout changement d'implantation.
- S'il repart sur le **répéteur de la terrasse**, l'hypothèse D est vraie, et
  c'est le Steering Wi-Fi qu'il faut examiner.

Ce test ne touche ni aux caméras, ni à la machine LPG, ni à la tablette. Il
coupe la télévision une minute.

### 18.6 Ce qui reste acquis malgré l'infirmation

- Le câble Ethernet de 3 m entre la Freebox et le Player reste la bonne action,
  et elle est **indépendante de toutes ces hypothèses**. Branché, le Player
  sort du Wi-Fi définitivement et libère du temps d'antenne sur le répéteur
  qui porte la chaîne LPG.
- L'IHM de la machine LPG `.122` est passée de -65 à **-59 dBm**, soit +6 dB.
  Gain réel mais non attribuable avec certitude au déplacement de la box,
  puisque cet appareil est rattaché au répéteur et non à la Freebox.
- Les réservations DHCP restent à faire, elles ne dépendent d'aucune hypothèse.

---

## 19. Test du redémarrage du Player, 8 décembre 2026

### 19.1 Résultat : hypothèse C confirmée, hypothèse D écartée

Surveillance du Freebox Player POP `DC:00:B0:45:F4:F7` toutes les 15 secondes
pendant la coupure et la remise sous tension :

| Temps écoulé | Émetteur | Signal |
|---|---|---|
| 0 à 45 s | Répéteur terrasse | -67 dBm |
| **60 s** | **FREEBOX** | **-63 dBm** |
| 75 s à 226 s | FREEBOX, stable | -61 à -64 dBm |

**Le Player s'est rattaché à la Freebox et y est resté.** La cause était bien
l'inertie d'association, pas le Steering Wi-Fi.

Gain : +5 dB, et surtout **un saut radio supprimé**, le Player parlant
désormais directement à la box au lieu de transiter par un répéteur.

### 19.2 Règle opérationnelle qui en découle

**Aucun appareil Wi-Fi déjà associé ne réévalue son choix de point d'accès de
lui-même.** Déplacer la box, ajouter un répéteur ou améliorer la couverture ne
produit strictement aucun effet sur le parc existant tant que les appareils
n'ont pas été redémarrés.

Cette règle explique rétrospectivement pourquoi le relevé du point 18.1 ne
montrait aucune migration, et elle aurait dû être énoncée avant l'essai.

### 19.3 Répartition de la charge

| Émetteur | Avant | Après |
|---|---|---|
| Freebox | 7 | **8** |
| Répéteur terrasse | 10 | **9** |
| Répéteur tiny | 2 | 2 |

Clients restants du répéteur terrasse : 2 caméras Reolink, 3 prises
connectées, un module Espressif, un iPhone, un Redmi, et **les deux appareils
de la chaîne LPG**.

### 19.4 Effet mesuré sur la chaîne LPG

| Cible | Avant, 8 déc. 13h | Après | Évolution |
|---|---|---|---|
| **IHM machine LPG `.122`**, latence moyenne | 36,3 ms | **19,6 ms** | **divisée par 1,9** |
| IHM, écart-type | 55,1 ms | **36,7 ms** | -33 % |
| IHM, latence minimale | non relevée | 6,4 ms | - |
| IHM, latence maximale | 146,5 ms | 188,7 ms | dégradée |
| Galaxy Tab A8 `.185`, moyenne | non relevée | 16,5 ms | - |
| Galaxy Tab, min / max | - | 8,8 / 106,2 ms | - |
| **Passerelle depuis le MacBook** | 4,2 ms | **2,4 ms** | **meilleur relevé du dossier** |

**Réserve de méthode importante :** le MacBook s'est déplacé entre les deux
séries, il est passé du chalet à la maison et du répéteur à la Freebox. La
comparaison n'est donc pas propre.

Elle est cependant **conservatrice** : lors du relevé précédent, le MacBook et
l'IHM étaient sur le même répéteur, donc à un seul saut l'un de l'autre.
Aujourd'hui le trajet comporte un saut de plus, MacBook vers Freebox vers
répéteur vers IHM, **et la latence moyenne a quand même été divisée par deux**.

### 19.5 Nouvelle hypothèse sur les pointes résiduelles

Les pointes à 188 ms de l'IHM et à 106 ms de la Galaxy Tab **ne ressemblent
pas à de la contention réseau**.

| Indice | Lecture |
|---|---|
| Minimum de l'IHM à **6,4 ms** | le trajet est capable d'une excellente latence |
| Perte de paquets **0 %** | aucune saturation, aucune collision |
| Pointes isolées, très au-dessus de la moyenne | comportement par à-coups |
| Les deux appareils concernés sont sous **Android** | - |

Cette signature est celle de **l'économie d'énergie Wi-Fi d'Android**, qui met
la radio en sommeil entre deux échanges et différe les paquets entrants. Elle
ne vient pas du réseau.

**Conséquence sur la stratégie :** la marge de progrès restante côté réseau
pour la chaîne LPG est **faible**. Le réseau fait désormais son travail.
Ce qui reste relève du comportement des appareils LPG eux-mêmes, et donc de
la question à poser au support LPG, point 14.7, toujours ouverte.

### 19.6 Actions restantes

| # | Action | Statut |
|---|---|---|
| 1 | Laisser la Freebox hors de l'armoire | fait, provisoire, à pérenniser |
| 2 | **Cordon Ethernet 3 m, Freebox vers Player POP** | à faire, < 10 €, rend le gain définitif |
| 3 | Réserver l'IP `.122` sur `C0:21:0D:DE:87:6E` | à faire, Freebox seule |
| 4 | Réserver l'IP `.185` sur `26:1E:69:4A:A7:34` | à faire, Freebox seule |
| 5 | Interroger LPG sur l'économie d'énergie et l'architecture | à faire, devient la question principale |

**Option à évaluer, non recommandée en l'état :** redémarrer l'IHM de la
machine LPG la rattacherait peut-être directement à la Freebox, désormais hors
de l'armoire, ce qui supprimerait un saut radio. Mais c'est un équipement
professionnel. À n'envisager qu'un jour sans cliente, et seulement si le gain
attendu le justifie, ce dont le point 19.5 fait douter.

Hors périmètre, définitivement : les caméras.
