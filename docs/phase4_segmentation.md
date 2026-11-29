# Phase 4 : Segmentation et détection des anomalies

## 7. Combien de types d'abonnés, et à quoi ressemble chacun ?

### Méthode

Il n'existe pas de colonne « type d'abonné » à prédire : les groupes doivent être découverts dans les données. C'est un problème d'apprentissage *non supervisé, traité avec l'algorithme **K-means* :

1. On choisit un nombre de groupes k.
2. L'algorithme initialise k centres.
3. Chaque abonné rejoint le centre le plus proche.
4. Chaque centre se déplace au milieu de son groupe.
5. Les étapes 3 et 4 sont répétées jusqu'à stabilisation.

### Variables utilisées

- *Variables de regroupement* : anciennete_mois, prix_mensuel_eur, distance_domicile_m, visites_par_mois, seances_coaching, reclamations.
- *Standardisation* (StandardScaler) : K-means regroupe les abonnés selon la distance qui les sépare. Sans standardisation, une variable comme la distance exprimée en mètres pourrait avoir beaucoup plus d'influence que le nombre de réclamations. Les groupes risqueraient alors d'être formés principalement selon la distance.
- *Variables exclues du regroupement* :
  - formule : fortement liée au prix ;
  - creneau_habituel et salle : non retenues parmi les variables numériques de regroupement ;
  - a_resilie : les groupes doivent être construits indépendamment de la résiliation. Celle-ci est observée *après* la formation des groupes, pour découvrir si certains profils partent plus que d'autres.

### Choix du nombre de groupes

Le marketing souhaite quatre messages, mais le nombre de groupes a été vérifié dans les données, pour k allant de 2 à 10 (n_init=10, random_state=42) :

- *L'inertie* mesure à quel point les groupes sont serrés (plus elle est basse, mieux c'est, mais elle baisse naturellement quand on ajoute des groupes).
- *Le score de silhouette* (de −1 à 1) mesure à quel point les groupes sont cohérents et bien séparés.

| k | Inertie | Silhouette |
|---|---:|---:|
| 2 | 2 983 | *0,429* |
| 3 | 2 483 | 0,276 |
| 4 | 2 180 | 0,268 |
| 5 | 1 946 | 0,253 |
| 6 | 1 802 | 0,216 |
| 7 | 1 695 | 0,221 |
| 8 | 1 574 | 0,223 |
| 9 | 1 493 | 0,230 |
| 10 | 1 397 | 0,237 |

- La silhouette est nettement plus élevée pour *k = 2* : la base se sépare plus nettement en deux grands blocs.
- Pour k = 3 à 5, la silhouette reste proche (0,25 à 0,28) : des sous-groupes existent, mais ils se chevauchent en partie.
- L'inertie ne présente pas de coude net ; ses baisses deviennent progressivement moins importantes.

*Avec k = 2, les deux blocs sont les **Premium* (183 abonnés, dont 178 Premium) et un groupe de 614 abonnés composé d'Essentiel et de Confort. Les abonnés du premier groupe paient environ deux fois plus, sont inscrits depuis trois fois plus longtemps, viennent plus souvent et font davantage de coaching. La distance et les réclamations sont relativement proches dans les deux blocs.

*Choix retenu : k = 4.* Sa silhouette est presque équivalente à celle de k = 3 (0,268 contre 0,276), et il correspond au besoin du marketing. Les frontières entre les trois groupes principalement non-Premium restent cependant moins nettes que la séparation initiale.

### Les quatre profils

| Groupe | Effectif | Caractéristiques | Résiliation |
|---|---|---|---:|
| *Les réguliers de proximité* | 307 (39 %) | Aucune réclamation, habitent près (2,1 km), 15 visites/mois, principalement Essentiel et Confort | 18,24 % |
| *Les fidèles Premium* | 170 (21 %) | Majoritairement Premium (62 €), 5 ans d'ancienneté, 22 visites/mois, 2,4 séances de coaching | *5,88 %* |
| *Les insatisfaits* | 192 (24 %) | 1,3 réclamation en moyenne, 14 visites/mois, principalement Essentiel et Confort | *39,06 %* |
| *Les éloignés* | 128 (16 %) | Habitent loin (6,4 km), 13 visites/mois, principalement Essentiel et Confort | *37,50 %* |

### Réponse

La base se divise d'abord en deux grands types : les *Premium* et *les autres*. Parmi les abonnés principalement non-Premium, trois profils se distinguent notamment par la distance et les réclamations, deux caractéristiques associées à la résiliation dans nos analyses.

Les insatisfaits et les éloignés présentent un taux de résiliation environ 1,6 fois supérieur à la moyenne générale (23,71 %).

Leurs caractéristiques différentes permettent de proposer des messages adaptés : aux insatisfaits, une réponse sur la qualité du service ; aux éloignés, une réponse sur l'accessibilité (horaires, parking, transfert vers une salle plus proche lorsque cela est possible).

Ces observations permettent d'orienter les actions commerciales, sans démontrer directement les causes de résiliation.

---

## 8. Quel groupe rapporte le plus, lequel coûte le plus ?

### Méthode

Pour chaque groupe :

- *Chiffre d'affaires mensuel théorique* : somme des prix mensuels de tous les abonnés du groupe, y compris ceux ayant résilié.
- *Chiffre d'affaires mensuel perdu* : somme des prix mensuels des abonnés ayant résilié.

Ces indicateurs permettent d'estimer la contribution économique des groupes et les pertes de revenus liées aux résiliations.

### Résultats

| Groupe | Effectif | Prix moyen | Résiliation | CA mensuel théorique | Part du CA | CA perdu | Part des pertes |
|---|---:|---:|---:|---:|---:|---:|---:|
| Réguliers de proximité | 307 | 30,49 € | 18,24 % | 9 361,05 € | 31,45 % | 1 604,71 € | 28,24 % |
| *Fidèles Premium* | 170 | 61,85 € | 5,88 % | *10 515,10 €* | *35,33 %* | 621,53 € | 10,94 % |
| *Insatisfaits* | 192 | 29,77 € | 39,06 % | 5 716,15 € | 19,21 % | *2 051,58 €* | *36,10 %* |
| Éloignés | 128 | 32,57 € | 37,50 % | 4 168,70 € | 14,01 % | 1 404,82 € | 24,72 % |

Le chiffre d'affaires mensuel théorique total est de 29 761,00 €, dont 5 682,64 € de revenus mensuels perdus à la suite des résiliations.

### Réponse

- *Le groupe qui rapporte le plus* : les *fidèles Premium. Ils représentent environ 21 % des abonnés mais **35,33 % du chiffre d'affaires mensuel théorique*, et résilient très peu.

- *Le groupe qui génère le plus de pertes liées aux résiliations* : les *insatisfaits. Ils représentent 19,21 % du chiffre d'affaires mensuel théorique mais **36,10 % des pertes* dues aux résiliations. C'est le groupe où une action de fidélisation présente un potentiel important.

- *Le groupe le moins prioritaire pour une campagne de rétention* : les *fidèles Premium*. Ils partent déjà très peu (5,88 %). Il faut continuer à bien les servir, mais les budgets de fidélisation devraient être orientés en priorité vers les insatisfaits et les éloignés.

Ces deux derniers groupes concentrent ensemble *60,82 % des pertes liées aux résiliations*, soit 3 456,40 € par mois.

En l'absence de données sur les coûts de fonctionnement et l'efficacité réelle des campagnes, nous ne pouvons pas déterminer la rentabilité exacte de chaque groupe ni affirmer qu'une campagne destinée aux Premium serait nécessairement non rentable.

---

## 9. Les abonnés atypiques

### Méthode : Isolation Forest

L'algorithme cherche à isoler chaque abonné en découpant la base au hasard, de nombreuses fois. Un abonné ordinaire, entouré d'abonnés qui lui ressemblent, demande généralement beaucoup de découpes pour être isolé ; un abonné atypique est isolé en moins de découpes.

Contrairement au repérage de la phase 1, colonne par colonne, cette méthode détecte des *combinaisons* de valeurs inhabituelles.

- Mêmes six variables standardisées que pour K-means.
- *Part d'atypiques fixée à 5 %* (contamination=0.05) : c'est un choix méthodologique, pas un résultat déterminé indépendamment par l'algorithme.
- random_state=42 pour assurer la reproductibilité.

### Combien et qui ?

*40 abonnés* atypiques, dont *35 Premium*.

| | Atypiques (40) | Autres abonnés (757) |
|---|---:|---:|
| Séances de coaching par mois | *3,58* | 0,65 |
| Visites par mois | *22,62* | 15,63 |
| Réclamations | *1,25* | 0,39 |
| Ancienneté | 56,78 mois | 26,53 mois |
| Distance | 4,51 km | 2,98 km |
| Résiliation | *7,50 %* | 24,57 % |

Les atypiques sont principalement des *super-utilisateurs Premium* : ils viennent très régulièrement, font environ cinq fois plus de coaching que les autres abonnés (et deux fois plus que les autres Premium : 4,00 séances contre 1,87), sont fidèles depuis longtemps et se plaignent environ trois fois plus.

Ce sont des clients très engagés et très exigeants. Les cinq atypiques non-Premium restent minoritaires et ne permettent pas de dégager un profil commun.

### Est-ce qu'on perd de l'argent avec eux ?

Le sujet ne précise ni si le coaching est inclus dans l'abonnement, ni son coût. Hypothèses retenues :

- Le coaching est *inclus* dans l'abonnement Premium.
- Une séance coûte *25 €* à FitZone (coût supposé d'une heure de coach, charges comprises).

Marge mensuelle partielle = prix mensuel − séances de coaching × 25 €.

Cette marge est dite partielle, car elle ne tient pas compte des autres coûts de fonctionnement des salles.

| Abonnés Premium | Effectif | Prix moyen | Coaching | Marge moyenne | Marge totale |
|---|---:|---:|---:|---:|---:|
| *Atypiques* | 35 | 64,31 € | 4,00 séances | *−35,69 €* | *−1 249,19 €* |
| Autres | 149 | 61,59 € | 1,87 séance | +14,78 € | +2 201,77 € |

Sous les hypothèses retenues, les 35 Premium atypiques présentent une marge mensuelle partielle négative de 1 249,19 €.

Dans un scénario complémentaire où le coaching serait également inclus dans les abonnements des cinq atypiques non-Premium, la marge partielle totale des 40 atypiques serait de *−1 175,98 € par mois*, soit environ 14 000 € par an si les conditions restaient identiques.

Dans ce scénario, leur marge partielle devient négative dès qu'une séance coûte plus de *16,78 €* à FitZone.

### Réponse

Nous avons identifié *40 abonnés atypiques* (environ 5 % de la base), presque tous Premium. Ce sont des clients particulièrement fidèles, mais leur consommation de coaching pourrait entraîner une marge négative sous les hypothèses retenues.

Le problème potentiel ne vient pas de ces clients mais de l'*offre* : un abonnement à prix fixe avec coaching inclus peut devenir moins rentable lorsque certains abonnés utilisent intensivement ce service.

*Piste de décision :* envisager de plafonner le nombre de séances de coaching incluses dans l'abonnement Premium (par exemple deux par mois, ce qui correspond approximativement à la consommation moyenne des autres Premium) et facturer les séances supplémentaires.

Cette proposition doit être étudiée après vérification des coûts réels du coaching et des conditions de l'abonnement Premium.

---

## Limites de la phase 4

- *Segmentation* : la séparation en quatre groupes est moins nette que la séparation en deux groupes (silhouette de 0,268 contre 0,429). Les frontières entre réguliers, insatisfaits et éloignés sont en partie floues.

- *Numérotation des groupes* : K-means numérote les groupes dans un ordre arbitraire. Les noms doivent être vérifiés si les données ou les variables changent.

- *Interprétation des profils* : les caractéristiques observées permettent d'identifier des associations avec la résiliation, mais ne démontrent pas directement ses causes.

- *Rentabilité des groupes* : le chiffre d'affaires perdu ne représente pas un coût réel de fonctionnement. Les charges associées aux différents groupes ne sont pas connues.

- *Part d'atypiques* : fixée à 5 % par choix. Une autre valeur donnerait un nombre différent d'atypiques.

- *Coût du coaching* : la conclusion de la question 9 dépend de deux hypothèses (coaching inclus dans le Premium, 25 € par séance). La simulation portant sur les 40 atypiques suppose également que le coaching est inclus dans les autres formules, ce qui n'est pas confirmé par le sujet.

- *Coût des réclamations* : les atypiques se plaignent environ trois fois plus, ce qui pourrait aussi représenter un coût de traitement, non chiffré ici.
