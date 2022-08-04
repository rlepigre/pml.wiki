Dans cette page, on documente des améliorations possibles de la syntaxe de PML, pour rendre le langage plus montrable à court terme.

# Révision de syntaxe

## Application de constructeurs

**Le problème de départ (Rodolphe, soulevé par Christophe) :** lorsqu'un constructeur à pour argument un record, dans la syntaxe actuelle de PML, on a beaucoup de crochets et de parenthèses. Par exemple dans `Cons[{hd = x; tl = xs}]`, on pourrait vouloir éliminer un des deux niveau de "parenthésage". Il faut quand même souligner les avantages et inconvénients de l'approche actuelle :
- (+) Pas d'ambiguïté pour le parsing, on sait qu'on a affaire à un constructeur dés qu'on rencontre le `[`.
- (+) On a automatiquement `f S[x]` reconnu comme `f (S[x])` comme `S[x]` est parsé comme un atome.
- (+) pas besoin de distinction syntactique entre les noms de constructeurs et les variables ou labels.
- (-) La syntaxe naturelle pour les constructeurs sans arguments est `S[{}]`, abrégé en `S[]`, mais c'est un peu lourd.
- (-) La séquence `S[{...}]` est un peu lourde.

### Rendre les espaces significatifs (Christophe)

Rendre les espaces significatifs, avec les applications sans espace prioritaires sur l'application avec espace. L'expression `f S(x)` est donc reconnue comme `f (S(x))`. L'application des variants à argument est une application normale.

**Rodolphe :** je n'aime pas trop cette idée, c'est pas assez usuel. 

**Question (Christophe) :** Faut-il faire ça aussi pour les infix ? On aurait `f x+1` reconnu comme `f (x+1)`, et `f x + 1` reconnu comme `(f x) + 1`.

**Christophe :** Je ne suis pas sur, je préfère toutes les applications prioritaires sur les les infix et espace non significatif sur les infix.

**Rodolphe :** non non non ! Il faut repartir du problème qu'on essaye de résoudre, on va trop loin.

### Classe syntactique distincte pour les variants (Rodolphe, par mail)

Utiliser une marque préfixe ou suffixe pour les variants, par exemple `$S` ou `#S`.
- (+) Plus besoin des crochets, on peut appliquer un variant avec l'application "normale".
- (+) On peut faire `#cons {hd = x; tl = xs}`, qui est moins lourd que `Cons[{hd = x; tl = xs}]` (même nombre de caractères).
- (-) On a besoin de parenthèses pour `f (#S x)`, au lieu de `f S[x]` avant (2 caractèrs de plus au total).
- (-) Confusion possible : appliquer un constructeur ce n'est pas comme appliquer une fonction.

**Conclusion (Rodolphe) :** ce qu'on a maintenant n'est pas si mal, et est plus concis en général (même si l'apparence est légèrement plus lourde, principalement sur les exemples triviaux).

### Variable "unbound" = variant (Christophe)

Pour ça on doit optimiser les messages d'erreur, pour ne pas "confuser" l'utilisateur, mais ça à l'air de pouvoir marcher.

## accolades pour les blocs, toujours optionnelles, donc deux syntaxes dans certains cas:
  
  * `fun x y z -> t` ou `fun x y z { t }`
  * `if c then a else b` (ou? `a if c else b`) ou `if c { a } else { b }`
  etc ...

## crochets pour les records!!!! parenthèse pour les tuples. Avec la convention
  qui émerge de mettre des records dans les variants, le code commençait à faire ça!

  Plutôt une vigule pour séparer les champs des records.

## au niveau type plus homogène entre somme et produit:

### Somme:

* `A of x | B of y` ou bien  `A of x + B of y`
* `x + y` = `Pi1 of x + Pi2 of y` ou si les variants on un caractère spécial, disons $, `x + y` = `$1 of x + $2 of y`
C'est un argument fort pour le caratère préfixant les variants.
* le black bold 0 unicode pour la somme vide

### Produit:

* `A : x * B : y`
* `x * y = 1 : x * 2 : y` (* ou le caractère unicode \times)
* le black bold 1 pour le produit vide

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