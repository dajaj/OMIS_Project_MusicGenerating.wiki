- Il faut tout d'abord mettre à jour sa remote-tracking de upstream : `git fetch upstream`
- Ensuite, il faut se placer dans la branch que l'on veut mettre à jour ou merger dans master.
- Puis on met jour par rapport à master : `git rebase upstream/master`
- On règle les [conflits][].
- Enfin, `git push`(quitte à rajouter `--force`si cela ne marche pas).

La merge request peut être faite, la branch a été mise à jour par rapport à master.

***
[Home](home)
***
[conflits]:rebase-et-conflits