Lorsqu'un nouveau commit est la correction d'un commit d42c389f, qui peut être plusieurs commits en arrière, il y a deux moyens de le signaler :
- `git commit --fixup=d42c389f` qui effectue automatiquement la seconde possibilité
- `git commit -m "fixup! <msg>"` avec `<msg>` le message du commit d42c389f

Ainsi, lors d'un `git rebase --autosquash` les deux commits seront combiné en un seul avec le message du premier.
***
[Home](home)
***