Pour ajouter le commit d42c389f à la branch B (même si le commit a été fait sur une autre branch),
- Se placer sur la branch B
- `git cherry-pick d42c389f`
- gérer les conflits s'il y en a (comme dans un [rebase][])
- s'il y a eu des conflits, `git cherry-pick --continue`

On peut toujours annuler un cherry-pick en cours avec `git cherry-pick --abort`
***
[Home](Home)
***
[rebase]: rebase-et-conflits