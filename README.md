# 🎓 Observatoire des Réussites Éducatives (Évaluations Répères CM1)

## 📝 Contexte et Description
Ce projet a pour objectif d'étudier et de visualiser les facteurs influençant la réussite scolaire à travers la création d'un observatoire de données. En combinant une solide expertise pédagogique acquise au sein de l'Éducation Nationale avec des compétences en Data Analyse, ce projet propose une approche analytique rigoureuse pour mieux comprendre les dynamiques des parcours éducatifs.

Ce dépôt contient l'ensemble du travail de préparation, d'analyse exploratoire et de modélisation ayant mené à la soutenance de ce projet.

## 🛠️ Stack Technique et Outils
* **Préparation et Nettoyage des données :** Python (Pandas, Numpy).
* **Analyse de données et Modélisation :** Scikit-learn, incluant la réduction de dimensionnalité via l'Analyse en Composantes Principales (ACP).
* **Requêtage et Transformation :** SQL.
* **Data Visualization :** Développement de tableaux de bord interactifs sur Power BI.

## 📂 Structure du Projet
* `data/` : Dossier contenant les données brutes et les bases nettoyées (les fichiers volumineux sont ignorés via `.gitignore`).
* `notebooks/` : Notebooks Jupyterétaillant l'Analyse Exploratoire des Données (EDA), le nettoyage et la modélisation statistique.
* `dashboards/` : Fichiers Power BI (`.pbix`) de l'observatoire ou exports PDF des visualisations.
* `presentation/` : Support visuel utilisé pour la soutenance finale du projet.

## 📊 Démarche Analytique
1. **Collecte et Nettoyage :** Traitement des valeurs manquantes, détection des valeurs aberrantes et standardisation des jeux de données liés à l'éducation.
2. **Analyse Exploratoire (EDA) :** Mise en évidence des corrélations majeures et des tendances globales liées aux facteurs de réussite.
3. **Modélisation Avancée :** Utilisation de l'ACP pour isoler les variables explicatives ayant le plus grand impact sur les résultats scolaires.
4. **Restitution :** Modélisation des données et création des reportings interactifs dans Power BI pour faciliter la prise de décision.

## 🚀 Installation et Exécution Locale

1. **Cloner le dépôt :**
   ```bash
   git clone [https://github.com/ton-nom-utilisateur/observatoire-reussite-educative.git](https://github.com/ton-nom-utilisateur/observatoire-reussite-educative.git)
   cd observatoire-reussite-educative
