# lux/data/bool





### Structs
##### And@Monoid&lt;Bool&gt;
`(lux/control/monoid;Monoid lux;Bool)`

##### Codec&lt;Text,Bool&gt;
`(lux/control/codec;Codec lux;Text lux;Bool)`

##### Eq&lt;Bool&gt;
`(lux/control/eq;Eq lux;Bool)`

##### Or@Monoid&lt;Bool&gt;
`(lux/control/monoid;Monoid lux;Bool)`

### Values
##### complement
```
Generates the complement of a predicate.
That is a predicate that returns the oposite of the original predicate.
```
`(All [a] (-> (-> a lux;Bool) a lux;Bool))`
