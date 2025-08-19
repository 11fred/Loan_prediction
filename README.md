# Prédiction du risque de crédit - Cameroun

Ce projet a pour objectif de construire un modèle de Machine Learning capable de prédire l'acceptation ou le refus d'une assurance à partir d'un jeu de données (`loan_data.csv`).  
Le modèle principal utilisé est une **SVM (Support Vector Machine)** avec une étape de **prétraitement**, **standardisation** et **évaluation des performances**.

---

## 📂 Structure du projet

- `loan_data.csv` : Dataset brut contenant les informations sur les prêts
- `main.py` ou `notebook.ipynb` : Code source du projet
- `requirements.txt` : Liste des dépendances Python
- `README.md` : Documentation du projet

---

## ⚙️ Étapes du projet

1. **Importation des bibliothèques et chargement des données**
   - pandas, numpy, seaborn, matplotlib, scikit-learn

2. **Analyse exploratoire**
   - Analyse univariée (boxplots, pie charts, distribution)
   - Analyse bivariée (relation variables quantitatives / qualitatives avec la cible)
   - Analyse multivariée (matrice de corrélation, heatmap)

3. **Prétraitement des données**
   - Encodage des variables catégorielles (`Male/Female`, `Yes/No`, `Graduate/Not Graduate`, etc.)
   - Remplacement des valeurs spéciales (ex: `Dependents = "3+"`)
   - Gestion des valeurs manquantes
   - Séparation des données en trainset et testset

4. **Standardisation**
   - Utilisation de `StandardScaler` pour mettre toutes les variables sur la même échelle

5. **Modélisation**
   - Utilisation d’un **SVM (Support Vector Classifier)** pour la classification
   - Évaluation avec **Accuracy** et **Recall**

---

## 📊 Résultats

- **Accuracy** : mesure la proportion de bonnes prédictions
- **Recall** : mesure la capacité à identifier correctement les cas positifs (acceptation du prêt)

---

## 🚀 Exécution

Cloner le projet puis installer les dépendances :

```bash
git clone https://github.com/votre-repo/credit-risk-prediction.git
cd credit-risk-prediction
pip install -r requirements.txt
