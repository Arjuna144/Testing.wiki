# lux/data/maybe





### Structs
##### Applicative&lt;Maybe&gt;
`(lux/control/applicative;Applicative lux;Maybe)`

##### (Eq&lt;Maybe&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (lux;Maybe a))))`

##### Functor&lt;Maybe&gt;
`(lux/control/functor;Functor lux;Maybe)`

##### (MaybeT Monad&lt;M&gt;)
`(All [a] (-> (lux/control/monad;Monad a) (lux/control/monad;Monad (All [b] (a (lux;Maybe b))))))`

##### Monad&lt;Maybe&gt;
`(lux/control/monad;Monad lux;Maybe)`

##### Monoid&lt;Maybe&gt;
`(All [a] (lux/control/monoid;Monoid (lux;Maybe a)))`

### Values
##### (lift-maybe Monad&lt;M&gt;)
`(All [a b] (-> (lux/control/monad;Monad a) (a b) (a (lux;Maybe b))))`
