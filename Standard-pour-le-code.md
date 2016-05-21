La _team-ia_ a établi des normes concernant la qualité du code. 
Celles-ci concernent des aspects comme le style du code, la documentation et les outils devant supporter tout ajout de code.


# Style du code

L'équipe utilise une variante de la [PEP-8](https://www.python.org/dev/peps/pep-0008/).

Les différences:

* La longueur d'une ligne est fixée à 120 caractères
* La documentation et les commentaires sont en **français** _(le code en lui-même est en anglais)_

Il existe un _linter_ pep8 qui permet de valider automatiquement du code source.
Cet outil est utilisé sur le serveur d'intégration continu et est employé lors de l'acceptation d'un _pull request_.


# Documentation et docstrings

Le code doit être obligatoirement documenté.
Ceci inclut au minimum la présence des docstrings selon la norme [PEP-257](https://www.python.org/dev/peps/pep-0257/).
Idéalement, les lignes de codes tordues, mais nécessaires, devraient être brièvement commentées.
Un individu qui procède à une lecture de code doit être capable de comprendre le code sans devoir questionner l'auteur directement.
À terme, une documentation HTML sera générée à partir des docstrings et mise en ligne.


# Tests unitaires

L'ensemble des fonctions et des modules doit être accompagné de ses tests unitaires.
L'objectif est une couverture de **90 %**.
Les tests unitaires doivent au minimum stresser les entrées et sorties courantes d'une fonction.