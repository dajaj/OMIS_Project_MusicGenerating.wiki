Pour supprimer une branch, il faut la supprimer en deux endroits :
- sur le dépôt si ce n'est pas une branch locale
- localement si la branch est suivie ou locale

***
### Suppression d'une branch du dépôt
Dans les 'Commits', aller sur 'Branch' puis supprimer la branch voulue.    
*En cas de doute, cloner la branch localement en tant que sauvegarde avant de la supprimer.*
***
### Suppression d'une branch localement
Suppression de la branch : `git branch -D nom_branch` (Il faut se positionner sur une autre branch avant)    
Si la branch est suivie, il faut aussi supprimer la remote-tracking branch : `git branch -d -r origin/nom_branch`    
***
[Home](home)
***