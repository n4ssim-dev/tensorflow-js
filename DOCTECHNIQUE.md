# 1. Qu’est‑ce que TensorFlow.js ? (version technique)
Tensorflow.js est une librairie destiné au machine learning en Javascript. Elle permet de faire tourner un modèle de machine learning sur un naviguateur ou sous Node.js. Elle permet de mobiliser des modèles pré-entrainés et de construire et entraîner des modèles directement avec Javascript à l'aide d'une API.

# 2. Explication du fonctionnement de TensorFlow.js

A la suite d'une connexion établis avec le serveur distant du modèle à l'aide d'un CDN ou d'une requête à son API(js). Les données produites par le modèle sont envoyés grâce à Javascript au DOM. Ces données peuvent être enrichis sur la base de données que l'on aura émise à travers l'API  tf.layers API en les surveillant à l'aide de l'api tfjs-vis. 

# 3. Comment charger un modèle

- #### Etablir une connexion à l'api Tfjs [(exemples)](https://github.com/tensorflow/tfjs) :
    * En javascript/typescript
    * Avec un framework Javascript
    * Avec Node.js
- #### Etablir une connexion avec le CDN ([exemple](performance_rnn/index.html))
    * En référencant dans une balise script dans le head du html le lien vers le script distribué par le distributeur du modèle 

# 4. Comment exécuter une prédiction [(source : googlecodelab)](https://codelabs.developers.google.com/codelabs/tfjs-training-regression/index.html#7)

Les étapes de formation d’un modèle auto-apprenant afin d'éxecuter une prédiction comprennent :

### 4.a Formulez votre tâche :

* Est-ce un problème de régression ou de classification ?
* Cela peut-il être réalisé avec un apprentissage supervisé ou un apprentissage non supervisé ?
* Quelle est la forme des données d’entrée ? À quoi devraient ressembler les données de sortie ?

### 4.b Préparez vos données :

* Nettoyez vos données et inspectez-les manuellement à la recherche de modèles lorsque cela est possible
* Mélangez vos données avant de les utiliser pour la formation
* Normalisez vos données dans une plage raisonnable pour le réseau neuronal. Habituellement, 0-1 ou -1-1 sont de bonnes plages pour les données numériques.
* Convertissez vos données en tenseurs

### 4.c Créez et exécutez votre modèle :

* Définissez votre modèle à l'aide de tf.sequential ou tf.model puis ajoutez-y des calques à l'aide de tf.layers.*
* Choisissez un optimiseur (adam est généralement un bon) et des paramètres tels que la taille du lot et le nombre d'époques.
* Choisissez une fonction de perte appropriée à votre problème et une mesure de précision pour vous aider à évaluer les progrès. MeanSquaredError est une fonction de perte courante pour les problèmes de régression.
Surveiller l'entraînement pour voir si la perte diminue

> L'exemple fourni dans l'entête de la partie 4 mentionne le codelab, il est répliqué en local dans le répertoire [`prediction/`](prediction/) pour executer localement la prediction de l'exemple il suffit de lancer un live server pour [`index.html`](prediction/index.html)

# 5. Comment interpréter les résultats

Plusieurs angles sont possible pour interpréter les résultats produits par une prédiction réalisé par un modèle auto-apprenant, une bonne approche est de choisir une métrique d'évaluation pour votre modèle que vous pouvez surveiller pendant l'entraînement. Une fois qu'il est entraîné, essayez de faire quelques tests de prédiction pour avoir une idée de la qualité des prédictions.

# 6. Comment afficher les résultats

Les résultats nous sont transmis en format .json par l'api, une idée générale de leur structure est à assimiler
> Est-ce un dictionnaire, une liste, des nombres, des dataframes, des charts ou bien des liens d'images qui nous sont renvoyés ?

 afin d'opérer à des manipulations du DOM en Javascript.