# lux/data/number

> Implementations of common structures for Lux's primitive number types.



### Macros
##### bin
```
## Given syntax for a binary number, generates a Nat.
(bin "11001001")
```

##### hex
```
## Given syntax for a hexadecimal number, generates a Nat.
(hex "deadBEEF")
```

##### oct
```
## Given syntax for an octal number, generates a Nat.
(oct "615243")
```

### Structs
##### Add@Monoid&lt;Frac&gt;
`(lux/control/monoid;Monoid lux;Frac)`

##### Add@Monoid&lt;Int&gt;
`(lux/control/monoid;Monoid lux;Int)`

##### Add@Monoid&lt;Nat&gt;
`(lux/control/monoid;Monoid lux;Nat)`

##### Add@Monoid&lt;Real&gt;
`(lux/control/monoid;Monoid lux;Real)`

##### Binary@Codec&lt;Text,Nat&gt;
`(lux/control/codec;Codec lux;Text lux;Nat)`

##### Bounded&lt;Frac&gt;
`(lux/control/bounded;Bounded lux;Frac)`

##### Bounded&lt;Int&gt;
`(lux/control/bounded;Bounded lux;Int)`

##### Bounded&lt;Nat&gt;
`(lux/control/bounded;Bounded lux;Nat)`

##### Bounded&lt;Real&gt;
`(lux/control/bounded;Bounded lux;Real)`

##### Codec&lt;Text,Frac&gt;
`(lux/control/codec;Codec lux;Text lux;Frac)`

##### Codec&lt;Text,Int&gt;
`(lux/control/codec;Codec lux;Text lux;Int)`

##### Codec&lt;Text,Nat&gt;
`(lux/control/codec;Codec lux;Text lux;Nat)`

##### Codec&lt;Text,Real&gt;
`(lux/control/codec;Codec lux;Text lux;Real)`

##### Enum&lt;Int&gt;
`(lux/control/enum;Enum lux;Int)`

##### Enum&lt;Nat&gt;
`(lux/control/enum;Enum lux;Nat)`

##### Eq&lt;Frac&gt;
`(lux/control/eq;Eq lux;Frac)`

##### Eq&lt;Int&gt;
`(lux/control/eq;Eq lux;Int)`

##### Eq&lt;Nat&gt;
`(lux/control/eq;Eq lux;Nat)`

##### Eq&lt;Real&gt;
`(lux/control/eq;Eq lux;Real)`

##### Hash&lt;Int&gt;
`(lux/control/hash;Hash lux;Int)`

##### Hash&lt;Nat&gt;
`(lux/control/hash;Hash lux;Nat)`

##### Hash&lt;Real&gt;
`(lux/control/hash;Hash lux;Real)`

##### Hex@Codec&lt;Text,Nat&gt;
`(lux/control/codec;Codec lux;Text lux;Nat)`

##### Max@Monoid&lt;Frac&gt;
`(lux/control/monoid;Monoid lux;Frac)`

##### Max@Monoid&lt;Int&gt;
`(lux/control/monoid;Monoid lux;Int)`

##### Max@Monoid&lt;Nat&gt;
`(lux/control/monoid;Monoid lux;Nat)`

##### Max@Monoid&lt;Real&gt;
`(lux/control/monoid;Monoid lux;Real)`

##### Min@Monoid&lt;Frac&gt;
`(lux/control/monoid;Monoid lux;Frac)`

##### Min@Monoid&lt;Int&gt;
`(lux/control/monoid;Monoid lux;Int)`

##### Min@Monoid&lt;Nat&gt;
`(lux/control/monoid;Monoid lux;Nat)`

##### Min@Monoid&lt;Real&gt;
`(lux/control/monoid;Monoid lux;Real)`

##### Mul@Monoid&lt;Frac&gt;
`(lux/control/monoid;Monoid lux;Frac)`

##### Mul@Monoid&lt;Int&gt;
`(lux/control/monoid;Monoid lux;Int)`

##### Mul@Monoid&lt;Nat&gt;
`(lux/control/monoid;Monoid lux;Nat)`

##### Mul@Monoid&lt;Real&gt;
`(lux/control/monoid;Monoid lux;Real)`

##### Number&lt;Frac&gt;
`(lux/control/number;Number lux;Frac)`

##### Number&lt;Int&gt;
`(lux/control/number;Number lux;Int)`

##### Number&lt;Nat&gt;
`(lux/control/number;Number lux;Nat)`

##### Number&lt;Real&gt;
`(lux/control/number;Number lux;Real)`

##### Octal@Codec&lt;Text,Nat&gt;
`(lux/control/codec;Codec lux;Text lux;Nat)`

##### Ord&lt;Frac&gt;
`(lux/control/ord;Ord lux;Frac)`

##### Ord&lt;Int&gt;
`(lux/control/ord;Ord lux;Int)`

##### Ord&lt;Nat&gt;
`(lux/control/ord;Ord lux;Nat)`

##### Ord&lt;Real&gt;
`(lux/control/ord;Ord lux;Real)`

### Values
##### +inf
```
Positive infinity.
```
`lux;Real`

##### -inf
```
Negative infinity.
```
`lux;Real`

##### nan
```
Not-a-number.
```
`lux;Real`

##### (nan? number)
```
Tests whether a real is actually not-a-number.
```
`(-> lux;Real lux;Bool)`
