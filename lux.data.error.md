# lux/data/error

### Types
##### Error
```
(type: (Error a)
  (# Error lux;Text)
  (# Success a))
```



### Structs
##### Applicative&lt;Error&gt;
`(lux/control/applicative;Applicative Error)`

##### (ErrorT Monad&lt;M&gt;)
`(All [a] (-> (lux/control/monad;Monad a) (lux/control/monad;Monad (All [b] (a (Error b))))))`

##### Functor&lt;Error&gt;
`(lux/control/functor;Functor Error)`

##### Monad&lt;Error&gt;
`(lux/control/monad;Monad Error)`

### Values
##### (fail message)
`(All [a] (-> lux;Text (Error a)))`

##### (lift-error Monad&lt;M&gt;)
`(All [a b] (-> (lux/control/monad;Monad a) (a b) (a (Error b))))`
