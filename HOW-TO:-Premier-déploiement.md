Pour les nouveaux membres du projet, cet article explique les éléments à installer et déployer afin d'avoir en main un environnement de travail minimal.

La team-ia n'impose pas d'environnement de développement standardisé. Il est seulement recommandé d'avoir un éditeur de texte ou IDE qui fournit au minimum la mise en évidence syntaxique pour python (syntax highlight). Idéalement, une intégration avec git, une gestion de projet, un correcteur, un débogueur et de pouvoir exécuté un script python sont des éléments recommandés. 

# Dépendances du projet

Le projet actuellement est écrit en Python 3. La distribution [Anaconda](https://www.continuum.io/downloads) est suggérée.

Comme éditeur de texte, [PyCharm](https://www.jetbrains.com/pycharm/download/#section=linux) est un bon choix. Au Au minimum, notepad++ peut faire le travail. Si un IDE est souhaité, il existe des modules d'intégration pour Eclipse.

Git est utilisé pour le versionnement du code source. Les interfaces graphiques font un excellent travail, cependant la documentation réfère aux commandes directement.

GrSim est actuellement le simulateur du projet. En windows, une version précompilé [est disponible](https://github.com/roboime/grSim/downloads). En Linux, il est recommandé de le compiler contre votre version distribution. La procédure est documenté.

(TODO: ajouter page pour compilation en Linux de grSim)

# Organisation des dépôts

Le projet utilise ces dépôts:

* StrategyIA
* RULEngine
* grSim
* Admin