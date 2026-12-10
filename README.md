# ran201-suse-storage

Longhorn `108.2.1+up1.10.2` installé par Fleet, en 2 bundles (`longhorn-crd`
puis `longhorn-app`), pour l'exercice 8-1 de la formation RAN201.

Copie de [`peteingithub/suse-storage`](https://github.com/peteingithub/suse-storage)
(commit `d769538`). Seul écart : le dépôt Helm. Depuis décembre 2026, l'index
de `https://charts.rancher.io` renvoie ces charts vers un registre OCI dont le
tag remplace `+` par `_`, et Fleet les refuse (`chart reference and version
mismatch: 108.2.1+up1.10.2 is not 108.2.1_up1.10.2`). Les charts sont lus ici
en `.tgz` dans la branche `release-v2.13` de
[`rancher/charts`](https://github.com/rancher/charts).

Dans Rancher, l'App Bundle se nomme `suse-storage` : le bundle de
`longhorn-app` attend `suse-storage-longhorn-crd`.
