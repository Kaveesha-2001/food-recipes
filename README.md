# Cuisine Prediction Using Recipe Ingredients 🍳📊

This repository contains a data science project aimed at analyzing world food recipes and predicting different cuisines based on their ingredients. It was created as a practice project to understand data processing, exploratory data analysis (EDA), and machine learning using Decision Trees.

## 🚀 Project Overview
The main goal of this project is to model a machine learning classifier that can look at a list of ingredients and classify which cuisine (e.g., Korean, Japanese, Chinese, Thai, Indian) the recipe belongs to.

## 📊 Dataset Information
The project uses a massive recipe dataset containing thousands of recipes across different countries. Each recipe is represented by its origin country and a binary indicator (`Yes` / `No` or `1` / `0`) for the presence of hundreds of unique ingredients.

Key global ingredients found in high frequencies across recipes include:
* **Egg** (21,022 occurrences)
* **Wheat** (20,775 occurrences)
* **Butter** (20,715 occurrences)
* **Onion** (18,078 occurrences)
* **Garlic** (17,351 occurrences)

## 🤖 Machine Learning Model
A **Decision Tree Classifier** (`DecisionTreeClassifier`) from `scikit-learn` was trained on a subset of Asian cuisines (Korean, Japanese, Chinese, Thai, Indian). 

### How the Model Decides (Root Splits):
1. **Cumin:** The very first split (Node #0) happens on `cumin`. If a recipe contains cumin, the model leans strongly towards predicting **Indian cuisine**.
2. **Roasted Sesame Seed:** If it doesn't contain cumin, the next major split looks for `roasted_sesame_seed` to filter out **Korean cuisine**.
3. **Fish / Ginger / Soy Sauce:** Subsequent splits leverage traditional Asian staple ingredients like fish sauce, ginger, starch, and soy sauce to distinguish between Thai, Chinese, and Japanese recipes.

## 🛠️ Technologies Used
* **Python 3.11**
* **Pandas** & **NumPy** (Data manipulation)
* **Scikit-learn** (Machine learning modeling)
* **Graphviz / Matplotlib** (Tree visualization)
