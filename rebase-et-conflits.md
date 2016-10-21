### Rebase    
Rebaser une branch A sur une branch B, c'est prendre tous les commits de B et les mettre derrière ceux de A. On réappliquer donc tous les commits de A à la suite de ceux de B. Seule A est modifiée.    

Pour faire cela, il suffit de se placer dans la branch A et de lancer la commande : `git rebase B`    

***

Un rebase peu se passer sans aucun problème, dans ce cas, il n'y a plus rien à faire.

Mais il peut aussi y avoir des conflits.

***

### Gestion des conflits    
Lorsque des conflits sont signalés, voici la marche à suivre :    

- Lancer `git status` afin d'indiquer clairement dans quels fichiers sont les conflits. Ces fichiers contiennent alors les deux versions des modifications apportées.
- Éditer les fichiers de manière à régler les conflits.
- Lancer `git add Nom_du_fichier_modifié` afin de signaler que les conflits sont réglés.
- Lancer `git rebase --continue` pour continuer le rebase.

On peut aussi utiliser un outil de gestion des conflits, comme **meld**. Alors il suffit de faire `git mergetool` puis `git rebase --continue`. **Attention :** avec meld, il faut appliquer toutes les modifications, *même celles qui ne sont pas en conflit*, car elles ne sont pas appliquées automatiquement.

**Important :** On peut toujours annuler le rebase et revenir à l'état initial en lançant `git rebase --abort`          
    
***
    
*Remarque :* A priori, on peut remplacer `git add x` par `git stage x`, mais alors on n'a pas d'autocomplétion git.    

***
[Home](home)
***