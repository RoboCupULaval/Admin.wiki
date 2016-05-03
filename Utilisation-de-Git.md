Git et github fournissent plusieurs outils intéressant pour la gestion, la maintenance et la distribution du code source du projet.

L'équipe de développement de l'intelligence artificielle utilise un processus de travail commun sur github:
fork - pull request - merge.

Le processus est expliqué et démontré et plusieurs commentaires pertinents ajoutés pour faciliter la plupart des cas de travaux.

# Base: versionnement et gestion du code source

_Si vous êtes familier avec le concept de versionnement et de son utilité, vous pouvez sauter cette section._

Les programmeurs font faces à deux problématiques récurrente lors du développement?
Comment modifier leur code source sans risquer de perdre des fonctionnalités et ne pas introduire de nouveaux bogues?
Comment partager ce code rapidement et efficacement avec les autres membres de l'équipe de développement?
Git et d'autres logiciels de la même famille (e.g: mercurial ou svn) s'attaque à ces problèmes.
Le programmeur peut utiliser git pour prendre un instantanée d'un ou plusieurs des fichiers de code sources et les sauvegarder dans une révision (commit). 

À partir de ce moment, il peut aussi partager ces révisions avec d'autres personnes. Les révisions existent dans un dépôt (repository) et plusieurs commandes git gèrent le transfert de révisions entre dépôts.
De plus git, fait un suivit de l'historique des révisions. Elles se suivent logiquement dans le temps sous la forme d'un arbre: un tronc commun et des branches qui divergent. Chaque révision possède un ou plusieurs ancêtres.
À l'aide de ces notions, un programmeur peut rapidement tester une nouvelle fonctionnalité ou une nouvelle approche et revenir en arrière si elle entraine des problèmes. Ceci permet aussi aux autres membres de l'équipe de continuer le développement de leur côté sans affecter le code source original.

# Base: Commandes essentielles de git

_Les commandes de la ligne de commandes sont présentées, le moyen d'effectuer telle action ou telle autre variera d'un GUI à l'autre._

En général, une commande prend la forme: `git command -switch options ...`.

* git clone _ssh://git@repository_url_

  Permet d'effectuer une copie sur son poste d'un dépôt, nécessite les droits de lectures.

* git add _filename1_ _filename2_ ...

  Fonctionne aussi sur un dossier et ajoute tous les éléments contenus dans le dossier.
  Obéit aux règles dans le .gitignore du dépôt, du dossier à partir duquel la commande est exécutée et du .gitignore_global de votre poste.

* git commit -m "Log message"

  Le message du journal sera affiché dans l'historique, voir la section sur le standard recommandé pour un message de journal.

* git fetch _remote_

  Récupère le dépôt décrit par _remote_.

* git merge origin/dev

  Merge la branche _dev_ du dépôt _origin_ dans la branche actuelle de votre dépôt.

* git pull origin

  git fetch origin et git merge _tracked branch_

* git checkout -b _branch_

  Créée une nouvelle branche _branch_ et change la branche courante vers celle-ci.

* git checkout _branch_

  Change la branche courante vers _branch_

* git checkout _branch_|_ref_ -- _filename1_ _filename2_ ...

  Récupère les fichiers décris après le _--_ de la branche ou de la référence indiqué.

* git revert _ref_

  Requiert un index propre et enregistre une révision qui défait les changements entre la révision actuelle et la révision visée: on retourne à la révision visée.

* git reset _path1_ _path2_ ...

  Effectue le contraire de git add, retire les changements de l'index.

Git possède beaucoup d'autres commandes et paramètres, l'aide est aisément accessible avec: `git help command`.

# Index et références

Une des particularités de git est l'existence de l'index (staging area). Git n'ajoute pas automatiquement les changements à un fichier suivit à la prochaine révision. Le programmeur est libre de choisir ce qu'il souhaite ajouter ou non. Avant que la révision soit enregistré, mais après que des changements soit ajouté à l'aide de git add ou git rm, ils sont dans l'index. Certaines commandes comme git reset travail actuellement sur l'index.

Une autre notion intéressante est que pour git, les branches n'existent pas vraiment. Il s'agit de référence légère. Lorsqu'un nouveau commit est ajouté à une branche, la référence est déplacé de commit. 

Un commit peut-être identifié uniquement à l'aide de son hash. Celui-ci est visible dans les logs (git log) et seulement les quelques premiers caractères sont nécessaire (5 ou 6).

Un autre type de référence est _HEAD_, la référence pointe sur la tête de la branche actuelle. Elle devient utile lorsqu'on la combine avec un marqueur: _HEAD~1_. Le **1** peut-être n'importe quel chiffre. Cette référence indique la révision précédente à la tête.

# Branches et standard master/dev

Les dépôts du projet à l'exception du dépôt d'Administration (Admin) respecte un standard assez simple.
Deux branches servent de tronc au développement: **master** et **dev**.

Elles représentent respectivement la version la plus stable du code et la version à jour du développement qui est stable: aucun bogue majeur ne devrait l'empêcher de fonctionner un minimum. 

Il est recommandé de passer à la branche dev pour ajouter des fonctionnalités et avant de commencer le travail, de bifurquer une branche à partir de la tête de dev. Cette nouvelle branche pourra être travaillé sans crainte d'introduire des instabilités liées à vos développement. Une fois votre travail terminé, mettez à jour la branche dev, effectuer un merge de dev dans votre branche de développement et finalement, merge votre branche dans dev. Ce dernier merge devrait être un _fast forward_.

# Processus de travail: fork - pull request - merge