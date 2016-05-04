L'article focus sur la compilation de grSim en linux. Une distribution Arch Linux est utilisée en exemple. TODO: soulever les différences avec Fedora et Debian. Pour windows, un distribuable est disponible à l'adresse suivante: [grSim](https://github.com/roboime/grSim/downloads).

Il est recommandé d'avoir environ 2 Go d'espace libre et au moins 1 Go de RAM.

# Outils de base

Plusieurs outils sont nécessaire. Dans les distributions des familles Fedora et Debian (e.g: Ubuntu), certains paquets de développement utilise le suffixe _-dev_. Entre paranthèse, le nom de package sur Arch Linux.

* toolchain de développement de la distribution (e.g: base-devel en Arch)
* qt4-dev (e.g: qt4)
* opengl (e.g: mesa)
* ode
* automake
* unzip

Le reste peut-être compilé, si un package dans la distribution peut fournir lib VarTypes, récupérer le, cette bibliothèque est compilée et installé à bras. La toolchain doit fournir le compilateur gcc/g++, les linkers, cmake et make au minimum.

# Récupération des sources de grSim, protobuf et de VarTypes

Le projet maintient un fork de [grSim](https://github.com/RoboCupULaval/grSim) et les sources de lib VarTypes sont disponible dans le dépôt suivant: [VarTypes](https://github.com/roboime/vartypes). Le [dépôt de protobuf](https://github.com/google/protobuf)
Cloner les dépôts.

# Compilation de lib VarTypes

Dans la ligne de commande, accéder au dossier du dépôt de VarTypes.

`$ make`
`$ sudo make install`

# Compilation de protobuf

Dans la ligne de commande, accéder au dossier du dépôt de protobuf.

`$ ./autogen`
`$ ./configure`
`$ make`
`$ sudo make install`

# Compilation de grSim

Dans la ligne de commande, accéder au dossier du dépôt de grSim.

`$ mkdir build && cd build`
`$ cmake ..`
`$ make`
`$ sudo make install`