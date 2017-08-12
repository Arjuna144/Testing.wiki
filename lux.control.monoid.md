# lux/control/monoid

### Types
##### Monoid
A way to combine (append) values.

Includes an identity (unit) value which doesn't alter any other value when combined with.
```
(sig: (Monoid a)
  (: a
     unit)
   (: (-> a a a)
     append))
```






