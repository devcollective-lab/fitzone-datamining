# Phase 3 — Fidélisation et priorisation des appels

## 1. Objectif

Cette troisième phase du projet FitZone consiste à identifier les abonnés présentant un risque élevé de résiliation afin d'améliorer l'efficacité des campagnes de fidélisation.

Chaque mois, 400 abonnés arrivent en fin d'engagement, mais l'équipe commerciale ne peut en contacter que 80.

L'objectif est donc de répondre aux questions 5 et 6 du projet :

- Quels abonnés appeler en priorité ?
- Est-il intéressant de doubler la capacité d'appel ?

Pour répondre à ces questions, nous avons construit un modèle de classification permettant d'estimer le risque de résiliation, puis réalisé une simulation économique pour évaluer l'intérêt des appels supplémentaires.

## 2. Préparation des données

Nous avons travaillé sur les 797 abonnés obtenus après le nettoyage des données lors de la phase 1.

La variable cible est `a_resilie`, qui indique si un abonné a résilié ou non son abonnement.

Nous avons sélectionné huit variables explicatives :

- `anciennete_mois`
- `formule`
- `prix_mensuel_eur`
- `distance_domicile_m`
- `creneau_habituel`
- `visites_par_mois`
- `seances_coaching`
- `reclamations`

Les variables catégorielles `formule` et `creneau_habituel` ont été transformées en colonnes numériques avec `pd.get_dummies()`.

L'identifiant de l'abonné et la salle n'ont pas été utilisés comme variables explicatives.

Nous avons ensuite séparé les données en deux ensembles :

- **637 abonnés (80 %)** pour l'entraînement.
- **160 abonnés (20 %)** pour le test.

Cette séparation a été réalisée avec `train_test_split()`, en utilisant `random_state=42` pour assurer la reproductibilité et `stratify=y` pour conserver une proportion similaire de résiliations dans les deux ensembles.

## 3. Choix et entraînement du modèle

Nous avons choisi la **régression logistique** comme modèle de classification.

Ce modèle permet non seulement de prédire si un abonné risque de résilier, mais également d'obtenir un score de résiliation compris entre 0 et 1.

Ces scores permettent de classer les abonnés par ordre décroissant de risque et de sélectionner ceux à contacter en priorité.

### Standardisation des variables

Les variables explicatives présentent des échelles différentes. Par exemple, la distance est exprimée en mètres, tandis que le nombre de réclamations prend des valeurs beaucoup plus faibles.

Nous avons donc utilisé `StandardScaler` pour standardiser les variables avant l'entraînement.

La standardisation et la régression logistique ont été regroupées dans une chaîne de traitement avec `make_pipeline()`.

Cette approche permet d'ajuster la standardisation uniquement sur les données d'entraînement, puis d'appliquer la même transformation aux données de test.

### Équilibrage des classes

Le jeu de données contient :

- 608 abonnés n'ayant pas résilié, soit 76,29 %.
- 189 abonnés ayant résilié, soit 23,71 %.

Les deux classes sont donc déséquilibrées.

Un modèle qui prédirait systématiquement l'absence de résiliation obtiendrait environ 76 % de bonnes réponses sur l'ensemble des données, sans identifier aucun abonné ayant résilié.

Nous avons utilisé le paramètre `class_weight="balanced"` afin d'accorder davantage de poids à la classe minoritaire pendant l'entraînement.

Les paramètres utilisés pour la régression logistique sont :

```python
LogisticRegression(
    max_iter=1000,
    class_weight="balanced",
    random_state=42
)
```

## 4. Évaluation du modèle de classification

Après l'entraînement, nous avons évalué le modèle sur les 160 abonnés du jeu de test.

### Métriques d'évaluation

Nous avons utilisé les métriques suivantes :

- **Accuracy** : proportion totale de prédictions correctes.
- **Précision** : proportion de véritables résiliés parmi les abonnés prédits comme résiliés.
- **Rappel** : proportion de résiliés correctement identifiés parmi l'ensemble des résiliés.
- **F1-score** : mesure combinant la précision et le rappel.

### Résultats obtenus

| Métrique | Résultat |
|---|---:|
| Accuracy | 71 % |
| Précision de la classe « oui » | 43 % |
| Rappel de la classe « oui » | 61 % |
| F1-score de la classe « oui » | 50 % |

### Matrice de confusion

| Valeur réelle / Valeur prédite | Non | Oui |
|---|---:|---:|
| Non | 91 | 31 |
| Oui | 15 | 23 |

Sur les 38 abonnés ayant réellement résilié dans le jeu de test, le modèle en identifie correctement 23.

Il classe également 31 abonnés n'ayant pas résilié comme présentant un risque de résiliation.

Dans le cadre d'une campagne de fidélisation, le rappel est particulièrement important, car l'objectif est de repérer un maximum d'abonnés susceptibles de partir.

Cependant, la capacité d'appel étant limitée, nous devons également tenir compte de la précision du ciblage.

## 5. Quels abonnés appeler en priorité ?

### Principe de priorisation

Une prédiction binaire ne suffit pas pour déterminer précisément quels abonnés contacter lorsque le nombre d'appels est limité.

Nous avons donc utilisé `predict_proba()` pour obtenir les scores de résiliation associés à la classe « oui ».

Les abonnés ont ensuite été classés par ordre décroissant de leur score de résiliation.

Cette méthode permet de sélectionner en priorité ceux qui présentent les risques estimés les plus élevés.

### Adaptation au jeu de test

Dans le contexte du projet, FitZone peut contacter 80 abonnés parmi 400, soit 20 % des abonnés arrivant en fin d'engagement.

Notre jeu de test contient 160 abonnés.

Afin de respecter cette proportion, nous avons sélectionné les 32 abonnés présentant les scores de résiliation les plus élevés.

### Résultats obtenus

| Indicateur | Résultat |
|---|---:|
| Nombre d'abonnés dans le jeu de test | 160 |
| Nombre total de résiliés | 38 |
| Nombre d'abonnés prioritaires | 32 |
| Résiliations réelles identifiées | 15 |
| Précision du ciblage | 46,88 % |
| Part des résiliés identifiés | 39,47 % |

En sélectionnant les 20 % d'abonnés les plus risqués, nous identifions environ 39,47 % des résiliés du jeu de test.

Une sélection aléatoire de 32 abonnés permettrait d'identifier en moyenne :

32 × (38 / 160) = 7,6 résiliés.

Notre méthode permet donc d'identifier 15 résiliés, contre environ 8 attendus avec une sélection aléatoire.

### Réponse à la question 5

Nous recommandons à FitZone d'appliquer le modèle aux 400 abonnés arrivant en fin d'engagement, de les classer selon leur score de résiliation et de contacter en priorité les 80 abonnés présentant les scores les plus élevés.

Les résultats obtenus sur notre jeu de test montrent que cette méthode permet d'identifier davantage d'abonnés à risque qu'une sélection aléatoire.

## 6. Faut-il doubler la capacité d'appel ?

### Comparaison des deux stratégies

Afin d'évaluer l'intérêt de doubler la capacité d'appel, nous avons comparé deux stratégies :

- Contacter 20 % des abonnés, soit 32 abonnés sur notre jeu de test.
- Contacter 40 % des abonnés, soit 64 abonnés sur notre jeu de test.

Ces proportions correspondent respectivement à 80 et 160 appels parmi les 400 abonnés du contexte FitZone.

| Indicateur | Capacité actuelle | Capacité doublée |
|---|---:|---:|
| Appels dans le contexte FitZone | 80 | 160 |
| Abonnés sélectionnés sur le jeu de test | 32 | 64 |
| Résiliations identifiées | 15 | 28 |
| Précision du ciblage | 46,88 % | 43,75 % |
| Part des résiliés identifiés | 39,47 % | 73,68 % |

Les 32 appels supplémentaires permettent d'identifier **13 résiliations supplémentaires**.

Doubler le nombre d'appels ne double donc pas le nombre de résiliations identifiées.

La précision globale du ciblage diminue légèrement, passant de 46,88 % à 43,75 %.

Il est alors nécessaire d'évaluer si les revenus potentiellement conservés grâce aux appels supplémentaires peuvent compenser leur coût.

### Hypothèses économiques

Le sujet ne fournit pas de données précises sur le coût des appels ni sur leur efficacité réelle.

Nous avons donc retenu trois hypothèses pour construire notre simulation économique.

| Hypothèse | Valeur |
|---|---:|
| Taux de réussite de fidélisation | 30 % |
| Revenu mensuel conservé par abonné fidélisé | 35 € |
| Coût d'un appel | 2 € |

Ces valeurs sont des hypothèses de simulation et non des données réelles de FitZone.

### Simulation économique

Nous avons d'abord estimé le nombre d'abonnés supplémentaires susceptibles d'être fidélisés :

Abonnés conservés = résiliations supplémentaires identifiées × taux de fidélisation

13 × 0,30 = 3,9 abonnés.

Nous avons ensuite calculé les revenus mensuels supplémentaires potentiellement conservés :

Revenus supplémentaires = abonnés conservés × revenu mensuel

3,9 × 35 = 136,50 €.

Le coût des appels supplémentaires est calculé de la manière suivante :

Coût supplémentaire = nombre d'appels supplémentaires × coût d'un appel

32 × 2 = 64 €.

Enfin, le gain net supplémentaire est obtenu en soustrayant le coût des appels aux revenus mensuels supplémentaires estimés.

**Gain net = revenus supplémentaires − coût supplémentaire**

Gain net = 136,50 − 64 = **72,50 €**.

### Résultats de la simulation

| Indicateur | Résultat |
|---|---:|
| Appels supplémentaires | 32 |
| Résiliations supplémentaires identifiées | 13 |
| Abonnés conservés estimés | 3,9 |
| Revenus mensuels supplémentaires estimés | 136,50 € |
| Coût des appels supplémentaires | 64,00 € |
| **Gain net supplémentaire simulé** | **72,50 €** |

La valeur de 3,9 abonnés correspond à une espérance calculée à partir du taux de fidélisation supposé, et non à un nombre réel d'abonnés fidélisés.

### Réponse à la question 6

Bien que doubler le nombre d'appels ne double pas le nombre de résiliations identifiées, notre simulation économique montre que les revenus supplémentaires estimés dépassent le coût des appels supplémentaires.

Sous les hypothèses retenues, les 32 appels supplémentaires génèrent un gain net simulé de **72,50 € sur le jeu de test**, en considérant un mois de revenus conservés.

Nous recommandons donc d'envisager le passage de 80 à 160 appels ciblés parmi les 400 abonnés arrivant en fin d'engagement.

Cette décision doit toutefois tenir compte du budget disponible, du coût réel des appels et du taux de réussite des actions de fidélisation.

## 7. Limites de notre analyse

Notre travail présente plusieurs limites.

Tout d'abord, le modèle a été évalué sur un seul jeu de test de 160 abonnés. Une validation supplémentaire sur de nouvelles données serait nécessaire pour confirmer ses performances.

Ensuite, les scores produits par la régression logistique permettent de classer les abonnés selon leur risque estimé, mais leur calibration n'a pas été vérifiée.

Le modèle a également été entraîné sur l'ensemble des profils d'abonnés disponibles, et non uniquement sur des abonnés arrivant en fin d'engagement.

Il serait nécessaire de vérifier que les variables explicatives sont disponibles avant la décision de résiliation afin d'éviter l'utilisation d'informations connues uniquement après le départ d'un abonné.

Enfin, la simulation économique repose sur des hypothèses concernant le taux de fidélisation, le revenu mensuel conservé et le coût des appels.

Les éventuels coûts des offres commerciales proposées pendant les appels ne sont pas pris en compte.

Le gain net simulé de 72,50 € correspond uniquement aux appels supplémentaires étudiés sur notre jeu de test. Il ne constitue pas un gain réellement observé ni une estimation directe du bénéfice total de FitZone.

## 8. Conclusion

Cette troisième phase nous a permis de construire un modèle de classification afin d'identifier les abonnés présentant les risques de résiliation les plus élevés.

La régression logistique permet de classer les abonnés selon leur score de résiliation et d'améliorer le ciblage des campagnes de fidélisation.

Sur notre jeu de test, les 32 premiers abonnés sélectionnés permettent d'identifier 15 résiliations, tandis que les 64 premiers permettent d'en identifier 28.

Notre simulation économique montre également que doubler la capacité d'appel peut être intéressant sous les hypothèses retenues, avec un gain net supplémentaire estimé à 72,50 €.

Ces résultats constituent une base pour formuler les recommandations commerciales finales du projet FitZone.
