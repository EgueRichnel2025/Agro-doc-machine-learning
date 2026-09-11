# 🌱 Agro Doc — Machine Learning

Système intelligent d’identification des maladies des cultures basé sur la **vision par ordinateur** et le **Machine Learning**.

## 📌 Présentation

**Agro Doc** est un projet d’intelligence artificielle destiné à assister les agriculteurs dans l’identification de certaines maladies affectant les cultures de **maïs** et de **tomate**.

Le modèle analyse une image d’une feuille et prédit la classe correspondant à son état ou à la maladie détectée.

> ⚠️ Le système constitue un outil d’aide à l’identification et ne remplace pas l’expertise d’un agronome ou d’un professionnel.

## 🎯 Objectifs

* Identifier automatiquement certaines maladies des cultures à partir d’images.
* Explorer l’utilisation de la vision par ordinateur dans l’agriculture.
* Faciliter la détection précoce des problèmes phytosanitaires.
* Intégrer un modèle de Machine Learning dans une application web.
* Mettre l’intelligence artificielle au service de l’agriculture en Afrique.

## 🌾 Cultures prises en charge

Le modèle reconnaît actuellement **6 classes** :

| Classe                       | Description               |
| ---------------------------- | ------------------------- |
| `maize_cercospora`           | Cercosporiose du maïs     |
| `maize_common_rust`          | Rouille commune du maïs   |
| `maize_healthy`              | Maïs sain                 |
| `maize_northern_leaf_blight` | Helminthosporiose du maïs |
| `tomato_healthy`             | Tomate saine              |
| `tomato_late_blight`         | Mildiou de la tomate      |

## 🤖 Modèle de Machine Learning

Le modèle repose sur **MobileNetV2**, un réseau de neurones convolutif pré-entraîné sur ImageNet.

### Architecture

* Modèle de base : **MobileNetV2**
* Poids initiaux : **ImageNet**
* Taille des images : **224 × 224 × 3**
* Extraction des caractéristiques avec MobileNetV2
* `GlobalAveragePooling2D`
* `Dropout(0.2)`
* Couche finale `Dense(6, softmax)`
* Optimiseur : **Adam**
* Learning rate : **0.001**
* Fonction de perte : **Sparse Categorical Crossentropy**
* Batch size : **32**
* Early Stopping : patience de **3 epochs**

### Prétraitement

Les images sont redimensionnées en **224 × 224 pixels** puis normalisées dans l'intervalle attendu par MobileNetV2 :

```text
[-1, 1]
```

## 📊 Jeu de données

Le jeu de données utilisé est un sous-ensemble de **PlantVillage** contenant :

**2 599 images**

Répartition :

| Classe                   | Nombre d'images |
| ------------------------ | --------------: |
| Maïs — Cercosporiose     |             500 |
| Maïs — Rouille commune   |             500 |
| Maïs — Sain              |             499 |
| Maïs — Helminthosporiose |             500 |
| Tomate — Saine           |             300 |
| Tomate — Mildiou         |             300 |
| **Total**                |       **2 599** |

Répartition des données :

* Entraînement : **2 079 images**
* Validation : **259 images**
* Test : **261 images**

## 📈 Performances

Le meilleur modèle a obtenu :

| Métrique                       |    Résultat |
| ------------------------------ | ----------: |
| Meilleure précision validation | **95,75 %** |
| Précision sur le jeu de test   | **93,49 %** |
| F1-score macro                 | **94,35 %** |

La précision de **93,49 %** correspond aux performances obtenues sur les **261 images du jeu de test** issu du sous-ensemble PlantVillage utilisé pour ce projet.

### Rapport de classification

| Classe                   | Précision |  Rappel | F1-score |
| ------------------------ | --------: | ------: | -------: |
| Maïs — Cercosporiose     |   88,64 % | 78,00 % |  82,98 % |
| Maïs — Rouille commune   |     100 % | 98,00 % |  98,99 % |
| Maïs — Sain              |     100 % |   100 % |    100 % |
| Maïs — Helminthosporiose |   78,95 % | 90,00 % |  84,11 % |
| Tomate — Saine           |     100 % |   100 % |    100 % |
| Tomate — Mildiou         |     100 % |   100 % |    100 % |

## ⚠️ Limites

Les résultats obtenus sur PlantVillage ne garantissent pas les mêmes performances dans des conditions agricoles réelles.

Les principales limites sont notamment :

* Les images du jeu de données sont relativement contrôlées.
* Les conditions d'éclairage réelles peuvent être différentes.
* Les feuilles peuvent être partiellement visibles ou endommagées.
* Plusieurs maladies peuvent présenter des symptômes visuellement similaires.
* La distinction entre certaines maladies du maïs reste perfectible.

La principale confusion observée concerne la **Cercosporiose** et l'**Helminthosporiose du maïs**.

## 🚀 Améliorations prévues

Plusieurs pistes peuvent améliorer le système :

1. Ajouter davantage d'images provenant de conditions agricoles réelles.
2. Augmenter la diversité des images utilisées pour l'entraînement.
3. Utiliser davantage de techniques d'augmentation de données.
4. Tester d'autres architectures de Deep Learning.
5. Effectuer du fine-tuning de MobileNetV2.
6. Ajouter de nouvelles maladies et de nouvelles cultures.
7. Déployer le modèle dans une application web ou mobile.
8. Ajouter un système de recommandations agricoles après l'identification.

## 🛠️ Technologies utilisées

* **Python**
* **TensorFlow / Keras**
* **MobileNetV2**
* **Deep Learning**
* **Computer Vision**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **PlantVillage**
* **Git / GitHub**

## 🧠 Architecture conceptuelle

```text
Image de la feuille
        ↓
Prétraitement
        ↓
Redimensionnement 224×224
        ↓
Normalisation [-1, 1]
        ↓
MobileNetV2
        ↓
Classification
        ↓
Classe prédite + confiance
```

## 🌍 Vision

L'objectif à terme est de contribuer au développement de solutions d'**intelligence artificielle accessibles et adaptées aux besoins agricoles africains**, notamment pour faciliter l'identification précoce des maladies et aider les agriculteurs dans leur prise de décision.

## 🏆 Contexte

Projet développé dans le cadre du **Deep Learning IndabaX Bénin 2026**.

Ce dépôt personnel permet également d'expérimenter différentes approches d'intégration d'un modèle de Machine Learning dans une application web.

## ⚠️ Avertissement

Ce modèle est un **prototype de recherche et d'expérimentation**. Ses prédictions ne doivent pas être considérées comme un diagnostic agronomique définitif.

Une vérification par un agronome ou un spécialiste reste recommandée avant toute décision de traitement.

