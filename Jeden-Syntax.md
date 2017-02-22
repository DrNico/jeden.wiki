The syntax accepted by Jeden is currently the following.

```
module      ::= '#module' ident statement* '#end'

statement   ::= decl

decl        ::= ident '::' type ':=' type ';'

type        ::= type2 '->' type      { Arrow $1 $2 }
              | '\' var type4        { Lambda $2 $3 }
              | 'forall' var type5   { Forall $2 $3 }
              | type2                { $1 }

type2       ::= type2 type3          { Apply $1 $2 }
              | type3                { $1 }

type3       ::= 'Type'               { Type }
              | var                  { Var $1 }
              | '(' type ')'         { $1 }

type4       ::= var type4            { Lambda $1 $2 }
              | '.' type             { $2 }

type5       ::= var type5            { Forall $1 $2 }
              | '.' type             { $2 }

var         ::= ALPHA (ALPHA | DIGIT | '_')*
```