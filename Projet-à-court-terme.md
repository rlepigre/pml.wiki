# Système de modules

Pour avoir un système de module, il faut transformer la syntaxe du toplevel de PML en un ensemble de sucre syntaxique qui
utilisent:

* Les records pour les champs calculer 
* les existentiels pour les types/expressions abstraites. 
* des redexs pour encoder des types ou expressions concrète.
* la dot notation qui permet d'accéder aux existentiels.
* des sous records pour les définitions mutuellement récursives de valeurs
* des tuples au niveau des expressions ou des paramètres en plus pour les types/expressions mutuellement récursive
* des let remontés devant le record pour des définitions privées.
 
# auto_prove un peu plus stable.

Trop de preuves auto qui ne passent pas devraient passer. Le fait que l'on ait un retour vers le futur dans Timed
a permis déjà des améliorations et un gain de performance. Il reste des bugs en particulier en présence de record.

# return syntactic sugar

See example https://github.com/rlepigre/pml/blob/check_sub/tests/return.pml

# Compilateur

Le langage étant petit, c'est facile si les variants et les labels de record sont codés par leur hash
et si on ne cherche pas trop à optimiser les appels de fonctions.

Le mieux est alors de coder les appels de fonctions avec des tails call et un argument pour la pile,
en utilisant l'une des calling convention de LLVM qui autorise les tails calls.

GC: Boehm ?

# Types de base

Il faudraut avoir au moins
* entiers de gmp 
* int32, int64, ...
* float32, float64
* tableau immutable
* caractère et chaîne

Problème: quels axiomes pour certains de ces types ? isomorphisme avec une définition en PML2 pure ?