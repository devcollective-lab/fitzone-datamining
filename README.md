# FitZone — Data Mining

FitZone est un projet de Data Mining visant à analyser les comportements des abonnés d'une chaîne de salles de sport afin de mieux comprendre les résiliations, prédire la fréquentation et identifier des opportunités de fidélisation.

À travers l'exploration des données et l'utilisation de méthodes statistiques et de Machine Learning, le projet cherche à proposer des recommandations concrètes pour améliorer la prise de décision.

## 1. Contexte du projet

FitZone est une chaîne fictive de 14 salles de sport implantées en Île-de-France, comptant près de 10 000 abonnés.

Sur la dernière année, les résiliations ont progressé de 30 %. L'entreprise souhaite mieux comprendre les facteurs associés à ces départs et améliorer ses actions de fidélisation.

L'étude repose sur deux fichiers CSV :

- `FitZone_abonnes.csv` : caractéristiques des abonnés, abonnements, habitudes de fréquentation et résiliations.
- `FitZone_salles.csv` : caractéristiques des salles de sport.

Ces données font l'objet d'une préparation avant les différentes analyses.

## 2. Objectifs

Le projet vise à répondre à plusieurs problématiques :

- Identifier les caractéristiques et comportements associés aux résiliations.
- Étudier la relation entre la distance domicile-salle et la résiliation.
- Prédire la fréquentation mensuelle des abonnés.
- Identifier les facteurs associés à la fréquentation.
- Déterminer quels abonnés contacter en priorité pour une campagne de fidélisation.
- Évaluer l'intérêt d'augmenter la capacité d'appel.
- Segmenter les abonnés selon leurs caractéristiques et comportements.
- Analyser l'intérêt économique des différents segments.
- Détecter les abonnés atypiques.

L'objectif final est de proposer **trois recommandations commerciales concrètes, justifiées par les résultats des analyses et accompagnées de bénéfices attendus**.

## 3. Technologies utilisées

Le projet utilise **Python 3.13** et les bibliothèques suivantes :

| Bibliothèque | Utilisation |
|---|---|
| Pandas | Manipulation et préparation des données |
| NumPy | Calcul numérique |
| Matplotlib | Visualisation des données |
| Seaborn | Visualisation statistique |
| Scikit-learn | Régression, classification, clustering et détection des anomalies |

Le développement repose sur des scripts Python (`.py`), sans notebooks Jupyter.

Les dépendances sont répertoriées dans `requirements.txt`.

## 4. Structure du projet

```text
fitzone-datamining/
├── data/
│   ├── raw/                  # Données originales
│   └── processed/            # Données nettoyées
├── src/
│   ├── __init__.py
│   ├── data_loader.py        # Chargement des données
│   ├── preprocessing.py      # Nettoyage et préparation
│   ├── exploration.py        # Analyse des résiliations et distances
│   ├── regression.py         # Prédiction de la fréquentation
│   ├── classification.py     # Prédiction des résiliations
│   ├── clustering.py         # Segmentation et détection des anomalies
│   ├── evaluation.py         # Évaluation des modèles
│   └── visualization.py      # Graphiques
├── outputs/
│   └── figures/              # Graphiques générés
├── docs/
│   ├── phase1_exploration_preprocessing.md
│   ├── phase2_analyse.md
│   ├── phase3_fidelisation_priorisation.md
│   ├── phase4_segmentation.md
│   ├── FitZone_Rapport.pdf
│   └── FitZone_Soutenance.pdf
├── main.py                   # Point d'entrée
├── requirements.txt          # Dépendances
├── .gitignore
└── README.md
```

La documentation des traitements et des résultats est disponible dans `docs/`.

Ce dossier contient également le rapport final et la présentation de soutenance au format PDF.

## 5. Installation et configuration

### 5.1. Cloner le dépôt

```bash
git clone https://github.com/devcollective-lab/fitzone-datamining.git
cd fitzone-datamining
```

### 5.2. Créer un environnement Python

Il est recommandé d'utiliser **Python 3.13** et un environnement virtuel dédié au projet.

Deux méthodes sont possibles : Conda ou `venv`.

#### Option A — Avec Conda

Créer l'environnement :

```bash
conda create -n fitzone-dm python=3.13 -y
```

L'activer :

```bash
conda activate fitzone-dm
```

#### Option B — Avec venv

**Sur macOS et Linux :**

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

**Sur Windows — PowerShell :**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Sur Windows — Invite de commandes (CMD) :**

```cmd
py -3.13 -m venv .venv
.venv\Scripts\activate.bat
```

Ces commandes supposent que Python 3.13 est déjà installé.

### 5.3. Installer les dépendances

Après activation de l'environnement :

```bash
python -m pip install -r requirements.txt
```

### 5.4. Vérifier l'installation

```bash
python --version
```

Puis :

```bash
python -c "import pandas, numpy, matplotlib, seaborn, sklearn; print('Environnement FitZone OK')"
```

### 5.5. Préparer les données

Les deux fichiers CSV d'origine sont disponibles dans `data/raw/` après le clonage du dépôt :

```text
data/raw/
├── FitZone_abonnes.csv
└── FitZone_salles.csv
```

Ces fichiers sont versionnés sur GitHub et conservés sans modification.

Après exécution du programme, les données nettoyées sont automatiquement enregistrées dans `data/processed/` :

```text
data/processed/
├── FitZone_abonnes_clean.csv
└── FitZone_salles_clean.csv
```

Les fichiers nettoyés sont générés localement et exclus du versionnement Git.

### 5.6. Exécuter le projet

Une fois les dépendances installées, lancer le programme depuis la racine du projet :

```bash
python main.py
```

Les traitements et analyses du projet comprennent :

- Le chargement, le nettoyage et la sauvegarde des données.
- L'analyse des résiliations et des comportements des abonnés.
- L'entraînement et l'évaluation des modèles de régression.
- La prédiction du risque de résiliation et la priorisation des appels.
- La segmentation des abonnés avec K-means.
- L'analyse économique des différents profils.
- La détection des abonnés atypiques avec Isolation Forest.

Les résultats sont affichés dans le terminal.

Les données nettoyées sont enregistrées dans `data/processed/` et les graphiques dans `outputs/figures/`.

Sept graphiques sont générés automatiquement :

```text
outputs/figures/
├── comparaison_modeles.png
├── inertie_clusters.png
├── predictions_regression.png
├── resiliations_creneau.png
├── resiliations_distance.png
├── resiliations_formule.png
└── silhouette_clusters.png
```

Ces graphiques sont générés localement et exclus du versionnement Git.

## 6. Méthodologie

Le projet a été organisé en cinq phases, conformément au guide de travail.

| Phase | Description | Statut |
|---|---|---|
| 1 | Exploration et préparation des données | Terminée |
| 2 | Analyse des comportements et prédiction | Terminée |
| 3 | Fidélisation et priorisation | Terminée |
| 4 | Segmentation et détection des anomalies | Terminée |
| 5 | Synthèse et finalisation | Terminée |

### Phase 1 — Exploration et préparation des données

**Statut : terminée.**

Cette phase a permis d'explorer les deux fichiers CSV, d'identifier les anomalies et de nettoyer les données.

Les principaux traitements concernent :

- La suppression de 40 doublons.
- Le traitement de 40 valeurs manquantes.
- La suppression de trois abonnés présentant une ancienneté négative.
- La correction de trois prix mensuels nuls.

Après nettoyage, nous disposons de **797 abonnés et 14 salles**, contre 840 abonnés initialement.

Les traitements sont détaillés dans [la documentation de la phase 1](docs/phase1_exploration_preprocessing.md).

### Phase 2 — Analyse des comportements et prédiction

**Statut : terminée.**

Cette phase répond aux questions 1 à 4 du projet :

- Analyse des résiliations selon les formules, les créneaux et les prix.
- Étude de la relation entre la distance domicile-salle et la résiliation.
- Prédiction de la fréquentation mensuelle avec une régression linéaire et un Random Forest.
- Évaluation et comparaison des modèles.

Le taux global de résiliation observé sur les 797 abonnés analysés est de **23,71 %**, soit 189 abonnés ayant résilié.

| Modèle | MAE | RMSE | R² |
|---|---:|---:|---:|
| Modèle de référence (DummyRegressor) | 3,38 | 4,43 | ≈ 0 |
| Régression linéaire | **2,27** | **2,81** | **0,596** |
| Random Forest optimisé | 2,41 | 3,08 | 0,514 |

La régression linéaire est retenue, car elle obtient les meilleurs résultats sur le jeu de test, avec une erreur absolue moyenne de 2,27 visites par mois.

Les résultats sont détaillés dans [la documentation de la phase 2](docs/phase2_analyse.md).

### Phase 3 — Fidélisation et priorisation

**Statut : terminée.**

Cette phase répond aux questions 5 et 6 du projet.

Une régression logistique avec équilibrage des classes a été entraînée pour estimer le risque de résiliation et classer les abonnés à contacter en priorité.

Les données ont été réparties en deux ensembles :

- 637 abonnés pour l'entraînement.
- 160 abonnés pour le test.

Le modèle obtient les résultats suivants sur le jeu de test :

| Indicateur | Résultat |
|---|---:|
| Exactitude (Accuracy) | 71 % |
| Précision des résiliés | 43 % |
| Rappel des résiliés | 61 % |
| F1-score des résiliés | 0,50 |

Sur le jeu de test de 160 abonnés, le classement selon le risque de résiliation permet d'obtenir les résultats suivants :

| Abonnés prioritaires | Résiliés identifiés |
|---|---:|
| 32 | 15 |
| 64 | 28 |

Ces sélections reproduisent les proportions de 80 et 160 appels parmi 400 abonnés.

Le doublement de la capacité d'appel permet d'identifier 13 résiliés supplémentaires sur le jeu de test.

Une simulation économique repose sur trois hypothèses :

- Un taux de rétention de 30 % parmi les résiliés contactés.
- Un revenu mensuel préservé de 35 € par abonné retenu.
- Un coût de 2 € par appel.

Sous ces hypothèses, le gain net supplémentaire simulé pour un mois est de **72,50 €** pour les 32 appels supplémentaires sur cet échantillon.

Ce résultat constitue une estimation et non un gain réellement mesuré lors d'une campagne de fidélisation.

Les résultats et les limites sont détaillés dans [la documentation de la phase 3](docs/phase3_fidelisation_priorisation.md).

### Phase 4 — Segmentation et détection des anomalies

**Statut : terminée.**

Cette phase répond aux questions 7 à 9 du projet.

L'algorithme K-means a été utilisé pour segmenter les abonnés à partir de six variables numériques standardisées.

Le nombre de clusters a été étudié à partir de l'inertie et du score de silhouette, pour des valeurs de K comprises entre 2 et 10.

Bien que K = 2 obtienne le meilleur score de silhouette (0,429), K = 4 a été retenu (0,268) afin de disposer de profils plus détaillés et exploitables sur le plan marketing.

Quatre profils ont été retenus :

| Profil | Effectif | Taux de résiliation |
|---|---:|---:|
| Les réguliers de proximité | 307 | 18,24 % |
| Les fidèles Premium | 170 | 5,88 % |
| Les insatisfaits | 192 | 39,06 % |
| Les éloignés | 128 | 37,50 % |

L'analyse économique des segments montre que les fidèles Premium représentent **35,33 % du chiffre d'affaires mensuel théorique**, tandis que les insatisfaits représentent **36,10 % du manque à gagner associé aux résiliations**.

Les insatisfaits et les éloignés concentrent ensemble 60,82 % des pertes liées aux résiliations, soit 3 456,40 € par mois.

L'algorithme Isolation Forest a ensuite permis d'identifier **40 abonnés atypiques, dont 35 Premium**, avec une proportion d'atypiques fixée à 5 %.

Ces abonnés se distinguent notamment par une fréquentation élevée, une utilisation importante du coaching et un nombre de réclamations supérieur à celui des autres abonnés.

Une simulation économique, fondée sur l'hypothèse d'un coaching inclus dans l'abonnement Premium et d'un coût de 25 € par séance, met en évidence une **marge mensuelle partielle simulée de −1 249,19 €** pour les 35 Premium atypiques.

En l'absence de données sur les coûts réels, cette simulation ne permet pas de déterminer leur rentabilité effective.

Les résultats, les hypothèses et les limites sont détaillés dans [la documentation de la phase 4](docs/phase4_segmentation.md).

### Phase 5 — Synthèse et finalisation

**Statut : terminée.**

Cette dernière phase a permis de :

- Vérifier et harmoniser le code des différentes phases.
- Finaliser l'organisation et les dépendances du projet.
- Vérifier le bon fonctionnement du programme.
- Vérifier la cohérence des réponses aux neuf questions.
- Synthétiser les principaux résultats des analyses.
- Formuler trois recommandations commerciales concrètes et justifiées.
- Finaliser la documentation et les livrables du projet.
- Préparer et réaliser la soutenance.

Le code des quatre premières phases a été harmonisé et l'arborescence du projet a été finalisée.

L'exécution complète du programme a été vérifiée dans l'environnement `fitzone-dm`. Les traitements, les modèles et les graphiques ont été générés sans erreur lors de cette vérification.

Les documentations des quatre phases ont été harmonisées avec les résultats du programme final.

#### Recommandations commerciales

À partir des résultats obtenus, trois recommandations ont été retenues.

**1. Doubler les appels de fidélisation**

Passer de 80 à 160 appels parmi les 400 abonnés arrivant en fin d'engagement, en ciblant les abonnés présentant les risques de résiliation les plus élevés.

- Justification : 13 résiliés supplémentaires identifiés sur le jeu de test.
- Gain attendu : davantage d'abonnés retenus et un gain net supplémentaire simulé de 72,50 € sur le jeu de test, sous les hypothèses retenues.

**2. Fidéliser les insatisfaits et les éloignés**

Rappeler les abonnés sous 48 heures après une réclamation et proposer aux abonnés éloignés un transfert vers une salle FitZone plus proche, lorsque cela est possible.

- Justification : ces deux profils concentrent 60,82 % des pertes liées aux résiliations.
- Gain attendu : améliorer la satisfaction, réduire les résiliations et préserver une partie des revenus perdus.

**3. Revoir l'offre Premium**

Envisager de limiter le nombre de séances de coaching incluses dans l'abonnement Premium à deux par mois et de facturer les séances supplémentaires, après vérification des coûts réels et des conditions contractuelles.

- Justification : une marge mensuelle partielle simulée de −1 249,19 € pour les 35 Premium atypiques.
- Gain attendu : améliorer l'équilibre économique de l'offre Premium et maîtriser les coûts liés au coaching.

Ces recommandations s'appuient sur les résultats des analyses. Leur efficacité réelle devra être évaluée après leur mise en application.

Le rapport final et le support de soutenance ont été finalisés et intégrés au dépôt.

## 7. Organisation du travail et collaboration

Le projet a été réalisé en groupe de cinq membres :

- MBUNGU Trésor
- MONTEIRO Marie-Christy
- Pakou Nathan
- FOZE Junior
- FAMPOU SIMO Ralph Dylan

Chaque membre a travaillé sur sa propre branche afin de développer et de vérifier ses contributions.

Les résultats et les approches ont ensuite été comparés collectivement. Les solutions retenues ont été intégrées progressivement à la branche principale.

### Gestion des branches

Les branches individuelles de travail ont été créées à partir de `main` :

```bash
git switch main
git pull origin main
git switch -c nom-de-branche
```

Les modifications ont été enregistrées avec des commits réguliers et explicites.

La publication des branches individuelles repose sur la commande suivante :

```bash
git push -u origin nom-de-branche
```

Une Pull Request permet de proposer les modifications à intégrer.

### Règles de collaboration

Les règles de collaboration définies pour le projet étaient les suivantes :

- Chaque membre travaille sur sa propre branche.
- Les contributions doivent être compréhensibles et justifiées.
- Les commits sont réalisés depuis les comptes GitHub individuels.
- Les travaux sont comparés avant toute intégration dans `main`.
- La branche `main` contient uniquement les contributions validées.
- L'intégration dans `main` est supervisée par le responsable du dépôt.

## 8. Livrables

Les livrables du projet comprennent :

- Le code source des traitements et des analyses.
- Les résultats des explorations et des modèles.
- Les graphiques et évaluations associés.
- Trois recommandations finales argumentées.
- La documentation des différentes phases.
- Le rapport final au format PDF.
- La présentation de soutenance au format PDF.

Les deux livrables PDF sont disponibles dans le dossier `docs/` :

| Document | Fichier | Statut |
|---|---|---|
| Rapport final | [FitZone_Rapport.pdf](docs/FitZone_Rapport.pdf) | Finalisé |
| Présentation de soutenance | [FitZone_Soutenance.pdf](docs/FitZone_Soutenance.pdf) | Finalisée |

## 9. Conclusion

Le projet FitZone a permis d'appliquer différentes méthodes de Data Mining à des problématiques concrètes de fréquentation, de résiliation et de fidélisation.

Les analyses réalisées ont permis de mieux comprendre les comportements des abonnés, d'identifier les profils prioritaires et de proposer des recommandations commerciales fondées sur les résultats obtenus.

Les cinq phases du projet sont terminées. Le code source, la documentation, le rapport final et le support de soutenance constituent la version finale du projet.