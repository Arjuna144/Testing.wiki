# lux/control/number

### Types
##### Number
Everything that should be expected of a number type.
```
(sig: (Number n)
  (: (lux/control/ord;Ord n)
     ord)
   (: (-> n n n)
     +)
   (: (-> n n n)
     -)
   (: (-> n n n)
     *)
   (: (-> n n n)
     /)
   (: (-> n n n)
     %)
   (: (-> n n)
     negate)
   (: (-> n n)
     signum)
   (: (-> n n)
     abs))
```






