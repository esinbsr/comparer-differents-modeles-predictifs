## Jour 1

Nous avons décider d’utiliser une structure propre et des environnement virtuel pour apprendre à initier nos projets correctement.

Le suivis de nos apprentissages sont dans la page “apprentissage”.

Nous avons utilisé gitlab pour le versionning du projet, notion pour répartir nos tâche et stocker notre travail, et création d’un environnement.

## Jour 2

—> Séparation des tâches, nous avons entendu qu’il n’y a pas de nettoyage à faire, Esin s’occupe de le prouver dans le notebook “Nettoyage” et Salomé se renseigne sur la normalisation et les techniques qui vont avec.

—> Nous avons décider de faire la modélisation avec et sans normalisation en même temps en parallèle chacune sur un pc pour comparer directement.

—>  Nous avons créer une courbe d’apprentissage, Salomé avec la normalisation et Esin sans, et les avons comparé.

## Questions :

### 1 : Quelles sont les features disponibles ?

['MedInc', 'HouseAge', 'AveRooms', 'AveBedrms', 'Population', 'AveOccup', 'Latitude', 'Longitude']

### 2 : Quelle est la cible ?

La médiane des maison : 'MedHouseValue’

### **3 :** Selon vous, ces données nécessitent-elles une normalisation ou un autre prétraitement ?

Pour certains modèle oui notamment les modèles qui s'appuient sur des mesures de distance (ici KNeighborsRegressor)

- Empêchent les caractéristiques à grande échelle de dominer le processus d'apprentissage.

### **4 :** Quels modèles semblent **robustes à l’échelle des données** ?

- LinearRegression
- RandomForestRegressor
- GradientBoostingRegressor

### **5 :** Quels modèles sont **très sensibles à la normalisation** ?

- KNeighborsRegressor
- MLPRegressor

### **6 :** Selon les résultats et les courbes d’apprentissage, pouvez-vous **classer chaque modèle** par type (linéaire, basé sur les distances, arbre, boosté, réseau de neurones) ?
| **Modèle** | Type de modèle | Sources |
| --- | --- | --- |
| LinearRegression    | Linéaire | https://scikit-learn.org/stable/modules/linear_model.html |
| KNeighborsRegressor | Basé sur les distances | https://scikit-learn.org/stable/modules/neighbors.html |
| RandomForestRegressor | Arbre | https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html |
| GradientBoostingRegressor | Optimisation de fonctions de perte différentiables arbitraires. | https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingRegressor.html?utm_source=chatgpt.com |
| MLPRegressor | Réseau de neuronnes | https://scikit-learn.org/stable/modules/neural_networks_supervised.html |

### **7 :** Quel modèle choisiriez-vous pour déployer en production et pourquoi ?

***MLPRegressor* OU *RandomForestRegressor*,**

Le *RandomForestRegressor* à les meilleurs prédictions (**0.8062**) mais le *MLPRegressor* a aussi de bonne prédictions après normalisation (**0.7668**) et il a une très bonne courbe d’apprentissage contrairement au *RandomForestRegressor*  qui a une bonne courbe mais pourrait presque être en overfitting.