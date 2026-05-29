# Documentation non technique TensorFlow.js
> Ce document vise à expliquer simplement ce qu’est un modèle pré‑entraîné et ce que permet TensorFlow.js

Public visé : 
* Direction
* Métiers non-tech

## 1. Qu’est‑ce qu’un modèle pré‑entraîné ? (version vulgarisée)
Dans le cycle de vie d'un modèle auto-apprenant (Machine learning) intervient une partie fondamentale qu'est "l'entraînement", càd le croisement entre les données ingérés mobilisés pour son apprentissage et sa logique (algorithmique). Un modèle pré entraîné ne nécessite pas de mobiliser d'importantes quantités de données ni de modifier sa logique et son fonctionnement pour le rendre opérationel.

## 2. Exemple

#### Performance RNN
C'est un modèle pré entrainé développé par Ian Simon and Sageev Oore [(sources)](source.txt) qui permet sur un piano simulé de 'composer' des performances originales sur la base de ce jeux de données :
- Yamaha e-Piano Competition dataset

## 3. Pourquoi les entreprises utilisent des modèles pré‑entraînés ?
Plusieurs entreprises ressentent le besoins de mobiliser des modèles d'apprentissage automatique dans leurs workflow sans passer par la phase de conception, d'entrainement, de support et de maintenabilité du modèle. La solution des modèles pré-entrainés se révèlent être un avantage clairs pour des raisons qu'on énumérera après.

## 4. Qu’est‑ce que TensorFlow.js ? (version vulgarisée)

Tensorflow.js est une [librairie Javascript]('https://docs.npmjs.com/about-packages-and-modules') qui permet de déployer des modèles d'apprentissage automatique (ML) directement sur une page web à l'aide du language de programmation Javascript.

## 5. Exemple concret
Il y a deux manière de mobiliser la librairie TensorFlow.js :
- #### Dans un script [(exemples)](https://github.com/tensorflow/tfjs) :
    * En javascript/typescript
    * Avec un framework Javascript
    * Avec Node.js
- #### Avec un CDN ([exemple](performance_rnn/index.html))
    * En référencant dans une balise script le lien vers le script distribué par le distributeur du modèle 

## 6. Avantages pour l’entreprise

Les avantges de l'approche modèles pré-entrainés pour une entreprises sont nombreux mais pourrais se résumer en 2 points :

*  Economie de temps
    - Les modèles pré-entrainés permettent de rapidement apporter une solution à un problème établis déja partiellement résolu et offre une solution opérationel dans de brefs délais.

* Economie de ressources
    - Les modèles pré-entrainés permettent aux équipes techniques de rapidement déployer un modèle auto-apprenant dans un projet sans se préoccuper des questions de budgets informatique, de temps de développement et de maintenance du dit modèle.

## 7. Limites
A chaque avantages son lot d'inconvénients, la solution modèles pré-entrainés bien que très avantageuse comporte son lot d'inconvénients :

* Manoeuvrabilité du modèle
    - En sa qualité de modèle pré-entrainés, ses avantages se révèlent aussi être des inconvénients, ces économies en temps et coûts de production ne permet pas au modèle d'être parfaitement aligné aux objectifs attendus.
* Qualité
    - Les modèles pré-entrainés étant souvent distribués par des tiers, la qualité de ceux-ci varie énormément 
* Sécurité
    - Ces modèles opérant selon leurs logique propres et étant facilement déployable ne doivent pas pour autant ne pas être extensivement étudié par assurer leurs conformités à votre architecture actuel (données, sécurité, application, hébergement...)

## 8. Conclusion non technique

Les modèles pré-entrainés représentent une solution de pointe pour des problèmes récurrent dans des workflows professionel et se distinguent par leurs facilités d'utilisation et de déploiement.

Ils se révelent être particulièrement efficaces pour solutionner des problématique communes et simples mais se retrouve souvent face à des limitations qui leurs sont propres lors du solutionnage de problèmes complexes ou rares.