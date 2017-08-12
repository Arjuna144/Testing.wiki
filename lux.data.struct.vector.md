# lux/data/struct/vector

### Types
##### Vector
```
(type: (Vector a)
  {# level Level
   # size lux;Nat
   # root (Hierarchy a)
   # tail (Base a)})
```

### Macros
##### vector
```
## Vector literals.
(vector 10 20 30 40)
```

### Structs
##### Applicative&lt;Vector&gt;
`(lux/control/applicative;Applicative Vector)`

##### (Eq&lt;Node&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Node a))))`

##### (Eq&lt;Vector&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Vector a))))`

##### Fold&lt;Vector&gt;
`(lux/control/fold;Fold Vector)`

##### Functor&lt;Vector&gt;
`(lux/control/functor;Functor Vector)`

##### Monad&lt;Vector&gt;
`(lux/control/monad;Monad Vector)`

##### Monoid&lt;Vector&gt;
`(All [a] (lux/control/monoid;Monoid (Vector a)))`

### Values
##### (add val vec)
`(All [a] (-> a (Vector a) (Vector a)))`

##### (at idx vec)
`(All [a] (-> lux;Nat (Vector a) (lux;Maybe a)))`

##### empty
`Vector`

##### empty?
`(All [a] (-> (Vector a) lux;Bool))`

##### (from-list list)
`(All [a] (-> (lux;List a) (Vector a)))`

##### (member? a/Eq vec val)
`(All [a] (-> (lux/control/eq;Eq a) (Vector a) a lux;Bool))`

##### (pop vec)
`(All [a] (-> (Vector a) (Vector a)))`

##### (put idx val vec)
`(All [a] (-> lux;Nat a (Vector a) (Vector a)))`

##### (size vector)
`(All [a] (-> (Vector a) lux;Nat))`

##### (to-list vec)
`(All [a] (-> (Vector a) (lux;List a)))`

##### (update idx f vec)
`(All [a] (-> lux;Nat (-> a a) (Vector a) (Vector a)))`
