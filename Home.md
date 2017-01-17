# Gaïa

Cet espace de collaboration est réservé au développeurs de Gaïa.  
Son seul but est de favoriser la collaboration plus simple, simultanée et intégrée de nos codes BetonQuest, Skript, ChestCommands ou autres.

***

## Pourquoi GitHub ?
 Contrairement à un FTP ou un DropBox, cette plateforme nous permet de travailler sur le même projet, sans qu'on ne puisse écrire du code les uns par dessus les autres. Le principe est simple ; voyons le code comme un arbre. Le code final constitue le _tronc_ de cet arbre. Lorsqu'un créateur veut créer ou modifier du code, il crée une _branche_ temporaire. Une fois que le créateur a fini de travailler sur son projet (nouvelle quête, nouveau Skript, ...) et qu'il est prêt à être intégré au tronc principal il peut en faire la demande.  
Chaque demande sera alors examinée par la communauté et on peut en discuter, améliorer, aider ou changer à nouveau la proposition. Seulement une fois que le code a été validé par tous, il pourra être intégré dans le _tronc_ principal.  
Les quelques lignes ci-dessous ont pour but de vous guider dans ce processus.

***

### Pré-requis

1 - Vu que nous n'utilisons que des fichiers .yml et .sk, le plus facile est de travailler, comme à notre habitude sur Notepad++. [(ici)](https://notepad-plus-plus.org/fr/)  

2 - Il faut avoir un compte GitHub (je ne vous ferais pas l'offense d'un lien).  

3 - Avoir téléchargé et installé GitHub Desktop pour plus de facilité. [(ici)](https://desktop.github.com/)  

### Installer un clone local

1 - Lorsque vous avez reçu votre invitation de collaboration sur le projet, lancez GitHub Desktop. Cliquez sur le "+" en haut à gauche. Gaia devrait être présent comme sur l'image ci-dessous.

![GitHub Instal](http://files.enjin.com/1186825/Ressources/githubinstal.jpg)

Cliquez sur le "Gaia".  
On devrait vous demander de définir le dossier local de code. Choisissez le judicieusement, ce sera comme un dossier DropBox, synchronisé avec le site sur lequel se trouve le code.  

2 - Créez une nouvelle branche en cliquant sur l'icône avec les trois bulles vides, en haut à gauche. Donnez votre nouvelle branche un nom distinctif (votre psuedo par exemple).  

![GitHub Instal](http://files.enjin.com/1186825/Ressources/githubinstal2.jpg)

Bravo ! Vous êtes prêt à modifier le code !

3 - Cliquez ensuite sur "update from master" en vous assurant d'être bien dans _votre_ branche. Il est crucial de ne _jamais_ travailler directement dans la branche "master". Sur l'image au dessus, vous voyez la branche "Hollish" juste à droite du symbole pour créer une nouvelle branche. Vous devriez avoir le code dans votre dossier local, qui devrait ressembler à ceci :

![GitHub Instal3](http://files.enjin.com/1186825/Ressources/githubinstal3.jpg)


***

### Modifier le code et le mettre sur GitHub

1 - Il vous suffit désormais de modifier vos fichiers dans votre dossier local avec notepad++. Enregistrez vos modifications. Ces modifications devraient apparaître automatiquement sur GitHub Desktop ;

![](http://files.enjin.com/1186825/Ressources/githubinstal5.jpg)

2 - L'image au dessus montre que j'ai ajouté (en vert) un message et que j'en ai retiré un autre (rouge) dans le fichier events.yml de hollish.  
Pour synchroniser vos fichiers avec le GitHub, cliquez sur "sync" en haut à droite.  
Pour une fois que vous avez terminé votre session de travail, vous devez effectuer un _commit_ pour définitivement intégrer votre code dans votre branche.  
Un _commit_ se fait en remplissant le formulaire "Summary" et "Description", en dessous de la liste des modifications que vous avez effectuées. Cliquez ensuite sur "Commit to" et assurez vous que ce soit dans _votre_ branche.