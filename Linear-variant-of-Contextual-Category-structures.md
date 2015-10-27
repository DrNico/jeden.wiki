
The different structures describing type formers in Contextual Categories, as described by Streicher and Lumsdaine, are not _linear_. They create copies of terms. It is actually possible to define all these structures as _linear_ rules, without copying. In such a formulation, a term is consumed when it is fed to a morphism of the contextual category.

There is one exception: the **Id** structure representing the Identity types are not exactly linear. The introduction rule is essentially a copy operation. The elimination rule is the exact opposite: given an object and its copy, delete the copy.

Enforcing linearity in all the other rules provides a nice discipline for a compiler: two terms are the same _only_ if they are related by the Identity type. Inhabitants of the Identity types can lower to a _reference_ to the original object.