Création d'une nouvelle branch:
 * sur Eclipse : clic droit sur la branch en cours, puis `Create Branch`
                (toujours décocher `Configure upstream for push and pull`)
 * en ligne de commande : `git checkout -b new_branch_name`

Puis ne surtout pas oublier de la synchroniser avec le dépot distant : 
`git push -u origin new_branch_name`  
**Exception :**  Si un [rebase][] doit être fait, la synchronisation avec le dépot distant se fait **après** le [rebase][].
***
[Home](home)  //  [Comment supprimer une branch](supprimer-une-branch)
***
[rebase]:rebase-et-conflits