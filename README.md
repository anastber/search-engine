# Recherche d'information dans la littérature scientifique

## Cadre du projet

Ce projet a été réalisé dans le cadre du cours MOD 7.2 (Introduction à la science des données, BE séances 4, 5 et 6), avec Julien Velcin et Antoine Becquet. Le but est de construire un moteur de recherche d'articles scientifiques. Pour un article donné (la requête), on a 5 articles qu'il cite (les positifs) et environ 25 articles pris au hasard (les négatifs). Le moteur doit classer les 5 articles cités devant les autres.

## Installation

```bash
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Placer les fichiers de données à la racine du projet (ils ne sont pas dans le repo).

## Données

| Fichier | Contenu |
|---|---|
| `corpus.jsonl` | 25 657 articles : `_id`, `title`, `text` (résumé), `metadata` |
| `queries.jsonl` | 1 000 requêtes : `_id`, `text` (titre seulement), `metadata` |
| `valid.tsv` | pour chaque requête, ses candidats avec un `score` : 1 = cité, 0 = pas cité |
| `test_final.tsv` | 300 requêtes et leurs candidats, sans les réponses |
| `sample_submission.csv` | le format à rendre : un score par paire requête / candidat |

Les `metadata` contiennent les auteurs (`authors`), l'année (`year`), les articles cités (`references`) et les articles qui citent (`cited_by`).

## Métriques

La métrique officielle de la compétition est l'**AUC-ROC** : la probabilité qu'un article cité ait un meilleur score qu'un article non cité. 1 = parfait, 0,5 = au hasard. Seul l'ordre des scores compte, pas leur valeur.

Dans le notebook, on classe les candidats de chaque requête, puis on fait la moyenne sur toutes les requêtes de :

- **Précision@5** : la part de vrais articles cités parmi les 5 premiers. 1 = parfait, environ 0,16 = au hasard (il y a en moyenne 4,93 articles cités parmi 30 candidats).
- **AUC** : l'AUC calculée requête par requête.

## Approches testées

Résultats sur `valid.tsv` :

| Approche | Précision@5 | AUC |
|---|---|---|
| **Creuse (mots)** | | |
| Comptage des mots, titre | 0,459 | 0,717 |
| Comptage, titre, sans mots-outils | 0,493 | 0,720 |
| TF-IDF, titre | 0,512 | 0,734 |
| TF-IDF, titre + résumé | 0,614 | 0,805 |
| TF-IDF, titre + résumé, stemming | 0,631 | 0,820 |
| **Thèmes** | | |
| LDA, 15 thèmes | 0,502 | 0,811 |
| **Dense (embeddings MiniLM)** | | |
| Titre | 0,810 | 0,960 |
| Titre + résumé | 0,804 | 0,956 |
| **Structure (graphe de citations)** | | |
| Titre + moyenne des voisins (alpha = 0,2) | 0,853 | 0,976 |
| Mélange titre / titre + résumé + voisins | 0,859 | 0,977 |
| **Année de publication** | | |
| Précédent + pénalité si le candidat est plus récent que la requête | 0,893 | 0,985 |
| **Autre encodeur : SPECTER** | | |
| Titre | 0,751 | 0,945 |
| Titre + résumé | 0,799 | 0,962 |
| Mélange + graphe + année | 0,875 | 0,981 |
| **Moyenne des scores MiniLM et SPECTER** | **0,897** | **0,986** |

Seul, SPECTER fait moins bien que MiniLM. La moyenne des scores des deux modèles donne en revanche notre meilleur résultat, et c'est elle que nous gardons pour la soumission finale. Le gain reste marginal par rapport à MiniLM seul, alors qu'il demande un second modèle et environ 20 minutes d'encodage en plus.

Pour le graphe, les requêtes sont retirées des voisins : sinon on utiliserait directement les liens entre une requête et ses réponses.

## Soumissions Kaggle

| Fichier | Méthode | AUC Kaggle |
|---|---|---|
| `submission.csv` | MiniLM, titre | 0,9614 |
| `submission_graph.csv` | + voisins dans le graphe (alpha = 0,2) | 0,9772 |
| `submission_mix.csv` | + mélange titre / titre + résumé | 0,9776 |
| `submission_year.csv` | + pénalité sur l'année | 0,9857 |
| `submission_specter.csv` | + moyenne avec les scores SPECTER (finale) | **0,9876** |

Les scores Kaggle suivent ceux obtenus sur `valid.tsv` : chaque étape améliore le résultat, et c'est la pénalité sur l'année qui apporte le plus. La soumission finale est `submission_specter.csv` ; elle ne gagne que 0,002 sur `submission_year.csv`, un gain marginal.

## Contributeurs

- Anas Tber ([anastber](https://github.com/anastber)) : [anas.tber@etu.ec-lyon.fr](mailto:anas.tber@etu.ec-lyon.fr)
- Ayman Rachidi ([AYR12](https://github.com/AYR12)) : [ayman.rachidi@etu.ec-lyon.fr](mailto:ayman.rachidi@etu.ec-lyon.fr)
- Yannick Xu ([yangerr2](https://github.com/yangerr2)) : [yannick.xu@etu.ec-lyon.fr](mailto:yannick.xu@etu.ec-lyon.fr)
