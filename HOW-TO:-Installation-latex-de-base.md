# Installation de latex et ses dépendance sous Windows

Pour pouvoir compiler des fichier .tex sous Windows, il faut d'abord installer [MiKTex](http://miktex.org/download) qui vient directement avec un gestionnaire de paquets. Suite à cette installation, il faut télécharger et installer un éditeur pour latex tel que [TeXnicCenter](http://www.texniccenter.org/download/). Au cours de l'installation, il vous demandera le chemin du compilateur; pointez vers le dossier de MiKTex et le tour est joué.

Normalement, plusieurs configurations seront créées lors de l'installation initiale. Par défaut, l'éditeur utilise "latex => DVI". Il faut aller modifier ceci pour "latex => pdf". À partir de ce moment, la compilation de fichier .tex va générer des fichiers pdf.

# Installation de latex et ses dépendance sous Debian/Ubuntu

Dans le cas de ces distributions linux, il faut d'abord installer TexLive. Il suffit d'écrire "sudo apt-get install texlive-full" dans un terminal. Pour ce qui est de l'éditeur, TexMaker fait parfaitement l'affaire. Il faut simplement écrire "sudo apt-get install texmaker" dans le terminal, puis d'attendre la fin de l'installation.
