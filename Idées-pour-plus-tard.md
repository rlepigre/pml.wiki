Ici on documente les idées qui ne seront pas implantées tout de suite, en général car la théorie n'est pas prête

# Compilateur optimisé

On peut ensuite essayer de récupérer les optimisation de PML1, mais PML2 possède des types vraiment
abstrait et on perd la data flow analysis gratuite de PML1. On peut faire quelque-chose en ajoutant
des graphes à chaque noeud de type représentant une approximation des types et des relations
entre ces graphes (qui deviennent des bi-graphes) représentant le sous typage. On devrait alors récupérer les
super optimisations de PML1 qui faisant de l'évaluation partielle piloté par le typage. 

# Effet algébrique = callcc + exception

On se propose d'avoir des effets algébriques comme en OCaml 5.0 mais sans limitation sur les continuations
(ou peut les restorer plusieurs fois) et sans déclaration avant des effets.

```
try
  ... raise (C[x]) ...
with
  C[x,alpha] -> ... restore t alpha ...
```


L'idée est que try with marche comme des exceptions usuelles, mais le raise
capture la continuation que l'on peut restaurer. Si on n'utilise pas la
continuation, on a les exceptions habituelles.

Le type des fonctions et le signe |- du séquent sont alors annotés par C+ si on
peut lever l'exception C et C- si on peut encore restaurer une continuation
capturée sous un C. C tout court si on a les deux.

La règle importante du delim (les autres sont assez faciles) est alors

```
|-_C-,⋯ t : u
----------------------
|-_⋯    delim C t : u
```

si ni t ni u ne mentionne C dans les annotation des flèches
(y compris dans les epsilons).

Je suis en train de regarder la sémantique, mais ce n'est pas si simple
de justifier cette règle. La régle actuelle du delim utilise vraiment le
modèle, en disant que si le type ne contient pas de flèche classique, il
ne depend pas de bottom et on peut changer bottom! Là il faut mettre
ensemble des bottom_C et pour l'instant j'ai du mal.

Pour exemple la preuve de `[ Inl of A; Inl of (non A) ]` (tier exclu) est alors

```
try
  Inl (raise C[x])
with
  C[x,alpha] → Inr (fun a { restore a alpha })
```

Ce qui donne un code assez clair.

# Code impératif

Une première idée est un module style timed dans aucune restriction sur la gestion du temps. 
On peut voir alors les temps comme une map qui donne la valeur des références, avec 
une implémentation qui utilise des références. 

Ce qu'il faut alors c'est une optimisation qui détecte qu'on ne garde par certains temps
et que l'on a donc pas à sauvegarder les temps passé ni à construire la liste de blocs
qui permet de restaurer les références.

Il y a aussi un pb de GC si une référence est modifiée deux fois et qu'aucun temps
n'est accessible entre les deux modifications, il faudrait raccourcir la liste chaînée,
sinon on a une fuite de mémoire.  