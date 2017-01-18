Ce plugin est développé par Co0sh et la documentation officielle et intégrale (en anglais) se trouve [ici](http://betonquest.betoncraft.pl/BetonQuestDevDocumentation.pdf).  
Ce guide a pour objectif de former à BetonQuest, spécifiquement dans le développement de Gaïa.  

### Principe du plugin

Le principe de BetonQuest est simple, mais il peut être rendu aussi complexe et complet que ce que l'on veut. Regardons d'abord à quoi ressemblent les fichiers du plugin. Comme on peut le voir dans le code présent sur GitHub, le dossier "BetonQuest" est divisé en plusieurs dossiers. On appellera chacun de ces dossiers un _package_. Chaque _package_ représente l'espace de travail personnel d'un Créateur.  
La structure d'un package est toujours la même. Il contient à son tour un dossier qui s'appelle _conversations_ et la liste suivante de fichiers:  
> conditions.yml  
> events.yml  
> items.yml  
> journal.yml  
> main.yml  
> objectives.yml  

Ce plugin sert majoritairement à donner une conversation à un PNJ. Cette conversation peut alors servir à énormément de choses allant du simple "Bonjour !" à la quête la plus complexe de Gaïa !  
Nous allons d'abord regarder comment assigner une conversation à un PNJ, puis nous allons nous intéresser plus amplement à la structure d'une conversation. C'est à partir des conversations que l'on abordera les conditions, les events, les objectives, les items et le journal.  

### Pré-requis

- Tous les fichiers sont ici de type ".yml". Ce format nécessite une indentation _exacte_ : aucune tabulation, mais uniquement des espaces.  
- Veiller au respect de l'apostrophe ; un en début et un en fin de phrase. Si vous voulez utiliser des apostrophes dans votre conversation, soit vous retirez les apostrophes en début et en fin de phrase, soit vous _doublez_ les apostrophes que vous souhaitez afficher. Par exemple:

>event_interne: 'message Ceci est un message sans apostrophes.'  
>event_interne2: message En revanche, j'ai décidé d'afficher deux apostrophes dans ce message.  
>event_interne3: 'message Je peux réécrire ce message comme ceci : En revanche, j''ai décidé d''afficher deux apostrophes dans ce message. Puisque j''ai doublé les apostrophes.'  

_Note_ : Penser les apostrophes sont obligatoires lorsque vous utilisez des caractères spéciaux !  

Si vous ne respectez pas l'orthographe exacte, votre fichier ne fonctionnera pas.  
Pensez à le vérifier systématiquement [ici](http://yaml-online-parser.appspot.com/).  

### Assigner une conversation à un PNJ

Une conversation est assignée à un PNJ dans le fichier _main.ml_ depuis votre package. Il vous faut connaître l'ID du PNJ pour lui assigner une conversation. Ci-dessous un extrait du main du _package_ default du serveur. On y voit que le PNJ avec l'ID 1 a la conversation "amiral".

> npcs:  
>   '1': amiral  
>   '12': pattefol  
>   '13': bill  
>   '14': boy  

Dans le dossier conversations, il existe alors un fichier "amiral.yml".

### Structure d'une conversation

Ce paragraphe sert pour expliquer comment structurer une conversation. Voyons d'abord les choses _incontournables_ dans un fichier de conversation. Reprenons l'exemple de l'Amiral.  

>quester: Amiral  
>first: [on va voir ça de suite !]
>stop: false  
>NPC_options:  
>player_options:  

Ces choses là devront toujours être présents dans un fichier de conversation.  
Le _quester_, c'est le nom qu'aura le PNJ lorsqu'il parlera (on choisira le même que ce qu'il a au dessus de la tête !), _stop_ une option à laisser tel quel et ensuite les deux gros "blocs" que vont constituer toutes les conversations. En effet, une conversation est un aller retour, un ping-pong constant entre PNJ et joueur.  
Hé mais attends ! Il a pas parlé de l'option _first_ !  
Il faut d'abord comprendre comment structurer les répliques d'un PNJ avant de pouvoir se servir d'un first.  
Reprenons l'Amiral et faisons le saluer le joueur dès qu'il l'aborde.  

>quester: Amiral  
>first: start  <------------------------------------ On a ajouté "first", qu'on appellera "nom interne de l'option")  
>stop: false  
>NPC_options:  
>  start:  <------------------------------------------ Qui se retrouve ici (indentation de 2 espaces !)  
>    text: Bonjour %player% ! Je m'appelle Amiral ! <---- Indentation de 4 espaces ici.
>player_options:  

Qu'est-ce qu'il se passe ici ?  
Au moment ou le joueur clique sur le PNJ, le PNJ va répondre par le "first". Or, dans le first nous avons indiqué comme option "start". (Notons qu'on aurait pu l'appeler tralalablalbla ou encore samereenstringdeguere que ç'aurait été pareil.)