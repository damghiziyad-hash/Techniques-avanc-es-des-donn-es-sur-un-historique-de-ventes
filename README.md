<div align="center">

<img src="assets/banner.svg" alt="Sales Intelligence Lab" width="100%"/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**D'un historique de ventes brut à des segments clients-jours et un modèle de prévision.**

</div>

## 🎯 Le projet

Travail pratique sur un historique **fictif** de ventes quotidiennes (2024–2025) : ventes, prix, visiteurs et promotions.

<img src="assets/pipeline.svg" alt="Nettoyage, anomalies, variables, segmentation, prévision" width="100%"/>

## 🧰 Méthodes

| Étape | Ce qui est fait |
|---|---|
| 🧹 Nettoyage | Doublons, indexation par date, interpolation des ventes manquantes |
| 🚨 Anomalies | Médiane mobile et `IsolationForest` |
| 🛠️ Variables | Jour, mois, week-end, décalages, moyenne sur 7 jours |
| 🧩 Segmentation | Standardisation, ACP, K-Means, score de silhouette |
| 🔮 Prévision | `RandomForestRegressor` avec découpage temporel |

## 📊 Résultats de la segmentation

L'ACP à 2 composantes conserve **76,9 %** de la variance. Le meilleur score de silhouette (**0,452**) est obtenu avec **k = 3**.

| Segment | Jours | Ventes moy. | Prix moy. | Visiteurs moy. |
|---|---:|---:|---:|---:|
| 🗓️ Jours ordinaires | 460 | 130 | 49,58 | 520 |
| 🏷️ Jours de promotion | 83 | 164 | 45,23 | 682 |
| 🎉 Week-ends sans promo | 188 | 165 | 49,66 | 661 |

## 🚀 Lancer le notebook

```bash
git clone https://github.com/damghiziyad-hash/NOM-DU-DEPOT.git
cd NOM-DU-DEPOT
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook TP_techniques_avancees_stagiaires.ipynb
```

## 📁 Structure

```text
├── README.md
├── TP_techniques_avancees_stagiaires.ipynb
└── assets/
    ├── banner.svg
    └── pipeline.svg
```

## 🔭 Pistes d'amélioration

- [ ] Calculer les décalages et la moyenne mobile uniquement à partir du passé
- [ ] Comparer le modèle à une référence naïve
- [ ] Ajouter la saison comme variable

---

<div align="center">

**Ziyad Damghi** · Étudiant en Intelligence Artificielle · Tétouan 🇲🇦

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/damghiziyad-hash)

⭐ Si ce projet vous plaît, laissez une étoile !

</div>