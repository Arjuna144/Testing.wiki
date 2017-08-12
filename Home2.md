# lux/data/struct/list



### Macros
##### zip
```
## Create list zippers with the specified number of input lists.
(def: #export zip2 (zip 2))

(def: #export zip3 (zip 3))

((zip 3) xs ys zs)
```

##### zip-with
```
## Create list zippers with the specified number of input lists.
(def: #export zip2-with (zip-with 2))

(def: #export zip3-with (zip-with 3))

((zip-with 2) i.+ xs ys)
```

### Structs
##### Applicative&lt;List&gt;
`(lux/control/applicative;Applicative lux;List)`

##### (Eq&lt;List&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (lux;List a))))`

##### Fold&lt;List&gt;
`(lux/control/fold;Fold lux;List)`

##### Functor&lt;List&gt;
`(lux/control/functor;Functor lux;List)`

##### (ListT Monad&lt;M&gt;)
`(All [a] (-> (lux/control/monad;Monad a) (lux/control/monad;Monad (All [b] (a (lux;List b))))))`

##### Monad&lt;List&gt;
`(lux/control/monad;Monad lux;List)`

##### Monoid&lt;List&gt;
`(All [a] (lux/control/monoid;Monoid (lux;List a)))`

### Values
##### (any? p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) lux;Bool))`

##### (as-pairs xs)
```
Cut the list into pairs of 2.

Caveat emptor: If the list has an uneven number of elements, the last one will be skipped.
```
`(All [a] (-> (lux;List a) (lux;List [a a])))`

##### (at i xs)
```
Fetches the element at the specified index.
```
`(All [a] (-> lux;Nat (lux;List a) (lux;Maybe a)))`

##### (concat xss)
`(All [a] (-> (lux;List (lux;List a)) (lux;List a)))`

##### (drop n xs)
`(All [a] (-> lux;Nat (lux;List a) (lux;List a)))`

##### (drop-while p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

##### (empty? xs)
`(All [a] (-> (lux;List a) lux;Bool))`

##### (enumerate xs)
```
Pairs every element in the list with it's index, starting at 0.
```
`(All [a] (-> (lux;List a) (lux;List [lux;Nat a])))`

##### (every? p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) lux;Bool))`

##### (filter p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

##### (find p xs)
```
Returns the first value in the list for which the predicate is true.
```
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;Maybe a)))`

##### (head xs)
```
Returns the first element of a list.
```
`(All [a] (-> (lux;List a) (lux;Maybe a)))`

##### (i.range from to)
```
Generates an inclusive interval of values [from, to].
```
`(-> lux;Int lux;Int (lux;List lux;Int))`

##### (indices size)
```
Produces all the valid indices for a given size.
```
`(All [a] (-> lux;Nat (lux;List lux;Nat)))`

##### (inits xs)
```
For a list of size N, returns the first N-1 elements.

Empty lists will result in a #;None value being returned instead.
```
`(All [a] (-> (lux;List a) (lux;Maybe (lux;List a))))`

##### (interpose sep xs)
```
Puts a value between every two elements in the list.
```
`(All [a] (-> a (lux;List a) (lux;List a)))`

##### (iterate f x)
```
Generates a list element by element until the function returns #;None.
```
`(All [a] (-> (-> a (lux;Maybe a)) a (lux;List a)))`

##### (last xs)
`(All [a] (-> (lux;List a) (lux;Maybe a)))`

##### (lift-list Monad&lt;M&gt;)
`(All [a b] (-> (lux/control/monad;Monad a) (a b) (a (lux;List b))))`

##### (member? eq xs x)
`(All [a] (-> (lux/control/eq;Eq a) (lux;List a) a lux;Bool))`

##### (n.range from to)
```
Generates an inclusive interval of values [from, to].
```
`(-> lux;Nat lux;Nat (lux;List lux;Nat))`

##### (partition p xs)
```
Divide the list into all elements that satisfy a predicate, and all elements that don't.
```
`(All [a] (-> (-> a lux;Bool) (lux;List a) [(lux;List a) (lux;List a)]))`

##### (repeat n x)
```
A list of the value x, repeated n times.
```
`(All [a] (-> lux;Nat a (lux;List a)))`

##### (reverse xs)
`(All [a] (-> (lux;List a) (lux;List a)))`

##### (size list)
`(All [a] (-> (lux;List a) lux;Nat))`

##### (sort &lt; xs)
`(All [a] (-> (-> a a lux;Bool) (lux;List a) (lux;List a)))`

##### (split n xs)
`(All [a] (-> lux;Nat (lux;List a) [(lux;List a) (lux;List a)]))`

##### (split-all n xs)
```
Segment the list in chunks of size n.
```
`(All [a] (-> lux;Nat (lux;List a) (lux;List (lux;List a))))`

##### (split-with p xs)
```
Segment the list by using a predicate to tell when to cut.
```
`(All [a] (-> (-> a lux;Bool) (lux;List a) [(lux;List a) (lux;List a)]))`

##### (tail xs)
```
For a list of size N, returns the N-1 elements after the first one.
```
`(All [a] (-> (lux;List a) (lux;Maybe (lux;List a))))`

##### (take n xs)
`(All [a] (-> lux;Nat (lux;List a) (lux;List a)))`

##### (take-while p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

##### zip2
`(All [a b] (-> (lux;List a) (lux;List b) (lux;List [a b])))`

##### zip2-with
`(All [a b c] (-> (-> a b c) (lux;List a) (lux;List b) (lux;List c)))`

##### zip3
`(All [a b c] (-> (lux;List a) (lux;List b) (lux;List c) (lux;List [a b c])))`

##### zip3-with
`(All [a b c d] (-> (-> a b c d) (lux;List a) (lux;List b) (lux;List c) (lux;List d)))`

# lux/data/struct/queue

### Types
##### Queue
```
(type: (Queue a)
  {# front (lux;List a)
   # rear (lux;List a)})
```



### Structs
##### (Eq&lt;Queue&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Queue a))))`

### Values
##### empty
`Queue`

##### empty?
`(All [a] (-> (Queue a) lux;Bool))`

##### (from-list entries)
`(All [a] (-> (lux;List a) (Queue a)))`

##### (member? a/Eq queue member)
`(All [a] (-> (lux/control/eq;Eq a) (Queue a) a lux;Bool))`

##### peek
`(All [a] (-> (Queue a) (lux;Maybe a)))`

##### (pop queue)
`(All [a] (-> (Queue a) (Queue a)))`

##### (push val queue)
`(All [a] (-> a (Queue a) (Queue a)))`

##### (size queue)
`(All [a] (-> (Queue a) lux;Nat))`

##### (to-list queue)
`(All [a] (-> (Queue a) (lux;List a)))`

# lux/data/struct/set

### Types
##### Set
```
(type: (Set a)
  (lux/data/struct/dict;Dict a a))
```



### Structs
##### Eq&lt;Set&gt;
`(All [a] (lux/control/eq;Eq (Set a)))`

##### Hash&lt;Set&gt;
`(All [a] (lux/control/hash;Hash (Set a)))`

### Values
##### (add elem set)
`(All [a] (-> a (Set a) (Set a)))`

##### (difference subs base)
`(All [a] (-> (Set a) (Set a) (Set a)))`

##### (empty? set)
`(All [a] (-> (Set a) lux;Bool))`

##### (from-list Hash&lt;a&gt; xs)
`(All [a] (-> (lux/control/hash;Hash a) (lux;List a) (Set a)))`

##### (intersection filter base)
`(All [a] (-> (Set a) (Set a) (Set a)))`

##### (member? set elem)
`(All [a] (-> (Set a) a lux;Bool))`

##### (new Hash&lt;a&gt;)
`(All [a] (-> (lux/control/hash;Hash a) (Set a)))`

##### (remove elem set)
`(All [a] (-> a (Set a) (Set a)))`

##### (size set)
`(All [a] (-> (Set a) lux;Nat))`

##### (sub? super sub)
`(All [a] (-> (Set a) (Set a) lux;Bool))`

##### (super? sub super)
`(All [a] (-> (Set a) (Set a) lux;Bool))`

##### to-list
`(All [a] (-> (Set a) (lux;List a)))`

##### (union xs yx)
`(All [a] (-> (Set a) (Set a) (Set a)))`

# lux/data/struct/stack

### Types
##### Stack
```
(type: (Stack a)
  (lux;List a))
```





### Values
##### empty
`Stack`

##### (empty? stack)
`(All [a] (-> (Stack a) lux;Bool))`

##### (peek stack)
`(All [a] (-> (Stack a) (lux;Maybe a)))`

##### (pop stack)
`(All [a] (-> (Stack a) (Stack a)))`

##### (push value stack)
`(All [a] (-> a (Stack a) (Stack a)))`

##### (size stack)
`(All [a] (-> (Stack a) lux;Nat))`

# lux/data/struct/tree

### Types
##### Tree
```
(type: (Tree a)
  {# value a
   # children (lux;List (Tree a))})
```

### Macros
##### tree
```
## Tree literals.
(tree Int 10)

(tree Int {10 [20
               {30 []}
               40]})
```

### Structs
##### (Eq&lt;Tree&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Tree a))))`

### Values
##### (branch value children)
`(All [a] (-> a (lux;List (Tree a)) (Tree a)))`

##### (flatten tree)
`(All [a] (-> (Tree a) (lux;List a)))`

##### (leaf value)
`(All [a] (-> a (Tree a)))`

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

# lux/data/struct/zipper

### Types
##### Zipper
Tree zippers, for easy navigation and editing over trees.
```
(type: (Zipper a)
  {# parent (lux;Maybe (Zipper a))
   # lefts (lux/data/struct/stack;Stack (lux/data/struct/tree;Tree a))
   # rights (lux/data/struct/stack;Stack (lux/data/struct/tree;Tree a))
   # node (lux/data/struct/tree;Tree a)})
```





### Values
##### (append-child value zipper)
`(All [a] (-> a (Zipper a) (Zipper a)))`

##### (branch? zipper)
`(All [a] (-> (Zipper a) lux;Bool))`

##### (children zipper)
`(All [a] (-> (Zipper a) (lux;List (lux/data/struct/tree;Tree a))))`

##### (down zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (end? zipper)
`(All [a] (-> (Zipper a) lux;Bool))`

##### (from-tree tree)
`(All [a] (-> (lux/data/struct/tree;Tree a) (Zipper a)))`

##### (insert-left value zipper)
`(All [a] (-> a (Zipper a) (lux;Maybe (Zipper a))))`

##### (insert-right value zipper)
`(All [a] (-> a (Zipper a) (lux;Maybe (Zipper a))))`

##### (leaf? zipper)
`(All [a] (-> (Zipper a) lux;Bool))`

##### (left zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (leftmost zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (next zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (parent zipper)
`(All [a] (-> (Zipper a) (lux;Maybe (Zipper a))))`

##### (prepend-child value zipper)
`(All [a] (-> a (Zipper a) (Zipper a)))`

##### (prev zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (remove zipper)
`(All [a] (-> (Zipper a) (lux;Maybe (Zipper a))))`

##### (right zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (rightmost zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (root zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (root? zipper)
`(All [a] (-> (Zipper a) lux;Bool))`

##### (set value zipper)
`(All [a] (-> a (Zipper a) (Zipper a)))`

##### (to-tree zipper)
`(All [a] (-> (Zipper a) (lux/data/struct/tree;Tree a)))`

##### (up zipper)
`(All [a] (-> (Zipper a) (Zipper a)))`

##### (update f zipper)
`(All [a] (-> (-> a a) (Zipper a) (Zipper a)))`

##### (value zipper)
`(All [a] (-> (Zipper a) a))`

# lux/data/sum

> Functionality for working with variants (particularly 2-variants).







### Values
##### (either f g s)
`(All [a b c] (-> (-> a c) (-> b c) (| a b) c))`

##### (left value)
`(All [a b] (-> a (| a b)))`

##### (lefts es)
`(All [a b] (-> (lux;List (| a b)) (lux;List a)))`

##### (partition xs)
`(All [a b] (-> (lux;List (| a b)) [(lux;List a) (lux;List b)]))`

##### (right value)
`(All [a b] (-> b (| a b)))`

##### (rights es)
`(All [a b] (-> (lux;List (| a b)) (lux;List b)))`

# lux/data/text





### Structs
##### Codec&lt;Text,Text&gt;
`(lux/control/codec;Codec lux;Text lux;Text)`

##### Eq&lt;Text&gt;
`(lux/control/eq;Eq lux;Text)`

##### Hash&lt;Text&gt;
`(lux/control/hash;Hash lux;Text)`

##### Monoid&lt;Text&gt;
`(lux/control/monoid;Monoid lux;Text)`

##### Ord&lt;Text&gt;
`(lux/control/ord;Ord lux;Text)`

### Values
##### (at idx x)
`(-> lux;Nat lux;Text (lux;Maybe lux;Char))`

##### concat
`(-> (lux;List lux;Text) lux;Text)`

##### (contains? sub text)
`(-> lux;Text lux;Text lux;Bool)`

##### (empty? text)
`(-> lux;Text lux;Bool)`

##### (enclose [left right] content)
```
Surrounds the given content text with left and right side additions.
```
`(-> [lux;Text lux;Text] lux;Text lux;Text)`

##### (enclose' boundary content)
```
Surrounds the given content text with the same boundary text.
```
`(-> lux;Text lux;Text lux;Text)`

##### (ends-with? postfix x)
`(-> lux;Text lux;Text lux;Bool)`

##### (index-of pattern x)
`(-> lux;Text lux;Text (lux;Maybe lux;Nat))`

##### (index-of' pattern from x)
`(-> lux;Text lux;Nat lux;Text (lux;Maybe lux;Nat))`

##### (join-with sep texts)
`(-> lux;Text (lux;List lux;Text) lux;Text)`

##### (last-index-of pattern x)
`(-> lux;Text lux;Text (lux;Maybe lux;Nat))`

##### (last-index-of' pattern from x)
`(-> lux;Text lux;Nat lux;Text (lux;Maybe lux;Nat))`

##### (lower-case x)
`(-> lux;Text lux;Text)`

##### (replace pattern value template)
`(-> lux;Text lux;Text lux;Text lux;Text)`

##### (replace-once pattern value template)
`(-> lux;Text lux;Text lux;Text lux;Text)`

##### (size x)
`(-> lux;Text lux;Nat)`

##### (split at x)
`(-> lux;Nat lux;Text (lux;Maybe [lux;Text lux;Text]))`

##### (split-all-with token sample)
`(-> lux;Text lux;Text (lux;List lux;Text))`

##### split-lines
`(-> lux;Text (lux;List lux;Text))`

##### (split-with token sample)
`(-> lux;Text lux;Text (lux;Maybe [lux;Text lux;Text]))`

##### (starts-with? prefix x)
`(-> lux;Text lux;Text lux;Bool)`

##### (sub from to x)
`(-> lux;Nat lux;Nat lux;Text (lux;Maybe lux;Text))`

##### (sub' from x)
`(-> lux;Nat lux;Text (lux;Maybe lux;Text))`

##### (trim x)
`(-> lux;Text lux;Text)`

##### (upper-case x)
`(-> lux;Text lux;Text)`

# lux/data/text/format

### Types
##### Formatter
A way to produce readable text from values.
```
(type: (Formatter a)
  (-> a lux;Text))
```

### Macros
##### format
```
## Text interpolation as a macro.
(format "Static part " (%t static) " doesn't match URI: " uri)
```



### Values
##### %ast
`(Formatter lux;AST)`

##### %b
`(Formatter lux;Bool)`

##### %bin
`(Formatter lux;Nat)`

##### %c
`(Formatter lux;Char)`

##### %f
`(Formatter lux;Frac)`

##### %hex
`(Formatter lux;Nat)`

##### %i
`(Formatter lux;Int)`

##### %ident
`(Formatter lux;Ident)`

##### (%list formatter)
`(All [a] (-> (Formatter a) (Formatter (lux;List a))))`

##### %n
`(Formatter lux;Nat)`

##### %oct
`(Formatter lux;Nat)`

##### %r
`(Formatter lux;Real)`

##### %t
`(Formatter lux;Text)`

##### %type
`(Formatter lux;Type)`

# lux/host

### Types
##### Boolean-Array
```
(type: Boolean-Array
  (host [Z))
```

##### Byte-Array
```
(type: Byte-Array
  (host [B))
```

##### Char-Array
```
(type: Char-Array
  (host [C))
```

##### Double-Array
```
(type: Double-Array
  (host [D))
```

##### Float-Array
```
(type: Float-Array
  (host [F))
```

##### Int-Array
```
(type: Int-Array
  (host [I))
```

##### Long-Array
```
(type: Long-Array
  (host [J))
```

##### Short-Array
```
(type: Short-Array
  (host [S))
```

### Macros
##### !!!
```
## Takes a (Maybe ObjectType) and returns a ObjectType.
## A #;None would get translated into a (null).
(!!! (??? (: java.lang.Thread (null))))

## =>
(null)

(!!! (??? "YOLO"))

## =>
## YOLO
```

##### ???
```
## Takes a (potentially null) ObjectType reference and creates a (Maybe ObjectType) for it.
(??? (: java.lang.String (null)))

## =>
#lux;None

(??? "YOLO")

## =>
(#lux;Some"YOLO")
```

##### array
```
## Create an array of the given type, with the given size.
(array Object +10)
```

##### array-length
```
## Gives the length of an array.
(array-length my-array)
```

##### array-load
```
## Loads an element from an array.
(array-load 10 my-array)
```

##### array-store
```
## Stores an element into an array.
(array-store 10 my-object my-array)
```

##### class-for
```
## Loads the class as a java.lang.Class object.
(class-for java.lang.String)
```

##### class:
```
## Allows defining JVM classes in Lux code.
## For example:
(class: #final (JvmPromise A) []

  (#private resolved boolean)
  (#private datum A)
  (#private waitingList (java.util.List lux.Function))

  (#public [] new [] []
           (exec (:= .resolved false)
             (:= .waitingList (ArrayList.new []))
             []))
  (#public [] resolve [{value A}] boolean
           (let [container (.new! [])]
             (synchronized _jvm_this
               (if .resolved
                 false
                 (exec (:= .datum value)
                   (:= .resolved true)
                   (let [sleepers .waitingList
                         sleepers-count (java.util.List.size [] sleepers)]
                     (map (lambda [idx]
                            (let [sleeper (java.util.List.get [(l2i idx)] sleepers)]
                              (Executor.execute [(@runnable (lux.Function.apply [(:! Object value)] sleeper))]
                                                executor)))
                          (i.range 0 (i.dec (i2l sleepers-count)))))
                   (:= .waitingList (null))
                   true)))))
  (#public [] poll [] A
           .datum)
  (#public [] wasResolved [] boolean
           (synchronized _jvm_this
             .resolved))
  (#public [] waitOn [{callback lux.Function}] void
           (synchronized _jvm_this
             (exec (if .resolved
                     (lux.Function.apply [(:! Object .datum)] callback)
                     (:! Object (java.util.List.add [callback] .waitingList)))
               [])))
  (#public #static [A] make [{value A}] (lux.concurrency.promise.JvmPromise A)
           (let [container (.new! [])]
             (exec (.resolve! (:! (host lux.concurrency.promise.JvmPromise [Unit]) container) [(:! Unit value)])
               container))))

## The vector corresponds to parent interfaces.
## An optional super-class can be specified before the vector. If not specified, java.lang.Object will be assumed.
## Fields and methods defined in the class can be used with special syntax.
## For example:
## .resolved, for accessing the "resolved" field.
## (:= .resolved true) for modifying it.
## (.new! []) for calling the class's constructor.
## (.resolve! container [value]) for calling the "resolve" method.
```

##### do-to
```
## Call a variety of methods on an object; then return the object.
(do-to vreq
  (HttpServerRequest.setExpectMultipart [true])
  (ReadStream.handler [(object [(Handler Buffer)]
                         []
                         ((Handler A) (handle [buffer A]) void
                          (lux/codata/io;run(do Monad<IO>
                                    [_ (write (Buffer.getBytes [] buffer) body)]
                                    (wrap [])))))])

  (ReadStream.endHandler [[(object [(Handler Void)]
                             []
                             ((Handler A) (handle [_ A]) void
                              (exec (do Monad<Promise>
                                      [#let [_ (lux/codata/io;run(close body))]
                                       response (handler (request$ vreq body))]
                                      (respond! response vreq))
                                [])))]]))
```

##### instance?
```
## Checks whether an object is an instance of a particular class.
## Caveat emptor: Can't check for polymorphism, so avoid using parameterized classes.
(instance? String "YOLO")
```

##### interface:
```
## Allows defining JVM interfaces.
(interface: TestInterface
  ([] foo [boolean String] void #throws [Exception]))
```

##### jvm-import
```
## Allows importing JVM classes, and using them as types.
## Their methods, fields and enum options can also be imported.
## Also, classes which get imported into a module can also be referred-to with their short names in other macros that require JVM classes.
## Examples:
(jvm-import java.lang.Object
  (new [])
  (equals [Object] boolean)
  (wait [int] #io #try void))

## Special options can also be given for the return values.
## #? means that the values will be returned inside a Maybe type. That way, null becomes #;None.
## #try means that the computation might throw an exception, and the return value will be wrapped by the Error type.
## #io means the computation has side effects, and will be wrapped by the IO type.
## These options must show up in the following order [#io #try #?] (although, each option can be used independently).
(jvm-import java.lang.String
  (new [(Array byte)])
  (#static valueOf [char] String)
  (#static valueOf #as int-valueOf [int] String))

(jvm-import #long (java.util.List e)
  (size [] int)
  (get [int] e))

(jvm-import (java.util.ArrayList a)
  ([T] toArray [(Array T)] (Array T)))

## #long makes it so the class-type that is generated is of the fully-qualified name.
## In this case, it avoids a clash between the java.util.List type, and Lux's own List type.
(jvm-import java.lang.Character$UnicodeScript
  (#enum ARABIC CYRILLIC LATIN))

## All enum options to be imported must be specified.
(jvm-import #long (lux.concurrency.promise.JvmPromise A)
  (resolve [A] boolean)
  (poll [] A)
  (wasResolved [] boolean)
  (waitOn [lux.Function] void)
  (#static [A] make [A] (JvmPromise A)))

## It should also be noted, the only types that may show up in method arguments or return values may be Java classes, arrays, primitives, void or type-parameters.
## Lux types, such as Maybe can't be named (otherwise, they'd be confused for Java classes).
## Also, the names of the imported members will look like ClassName.MemberName.
## E.g.:
(Object.new [])

(Object.equals [other-object] my-object)

(java.util.List.size [] my-list)

Character$UnicodeScript.LATIN
```

##### null
```
## Null object reference.
(null)
```

##### object
```
## Allows defining anonymous classes.
## The 1st vector corresponds to parent interfaces.
## The 2nd vector corresponds to arguments to the super class constructor.
## An optional super-class can be specified before the 1st vector. If not specified, java.lang.Object will be assumed.
(object [java.lang.Runnable]
  []
  (java.lang.Runnable (run) void
                      (exec (do-something some-input)
                        [])))
```

##### synchronized
```
## Evaluates body, while holding a lock on a given object.
(synchronized object-to-be-locked
  (exec (do-something ...)
    (do-something-else ...)
    (finish-the-computation ...)))
```

##### try
```
## Covers the expression in a try-catch block.
## If it succeeds, you get (#;Right result).
## If it fails, you get (#;Left error+stack-traces-as-text).
(try (risky-computation input))
```

##### with-open
```
## Creates a local-binding with the desired resources, and runs the body (assumed to be in the IO type).
## Afterwards, closes all resources (assumed to be subclasses of java.io.Closeable), and returns the value resulting from running the body.
(with-open [my-res1 (res1-constructor ...)
            my-res2 (res1-constructor ...)]
  (do Monad<IO>
    [foo (do-something my-res1)
     bar (do-something-else my-res2)]
    (do-one-last-thing foo bar)))
```



### Values
##### (b2l value)
```
## Type converter.
## From:
java.lang.Byte

## To:
java.lang.Long
```
`(-> (host java.lang.Byte) (host java.lang.Long))`

##### (c2b value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Byte
```
`(-> (host java.lang.Character) (host java.lang.Byte))`

##### (c2i value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Integer
```
`(-> (host java.lang.Character) (host java.lang.Integer))`

##### (c2l value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Long
```
`(-> (host java.lang.Character) (host java.lang.Long))`

##### (c2s value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Short
```
`(-> (host java.lang.Character) (host java.lang.Short))`

##### (d2f value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Float
```
`(-> (host java.lang.Double) (host java.lang.Float))`

##### (d2i value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Integer
```
`(-> (host java.lang.Double) (host java.lang.Integer))`

##### (d2l value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Long
```
`(-> (host java.lang.Double) (host java.lang.Long))`

##### (f2d value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Double
```
`(-> (host java.lang.Float) (host java.lang.Double))`

##### (f2i value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Integer
```
`(-> (host java.lang.Float) (host java.lang.Integer))`

##### (f2l value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Long
```
`(-> (host java.lang.Float) (host java.lang.Long))`

##### (i2b value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Byte
```
`(-> (host java.lang.Integer) (host java.lang.Byte))`

##### (i2c value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Character
```
`(-> (host java.lang.Integer) (host java.lang.Character))`

##### (i2d value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Double
```
`(-> (host java.lang.Integer) (host java.lang.Double))`

##### (i2f value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Float
```
`(-> (host java.lang.Integer) (host java.lang.Float))`

##### (i2l value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Long
```
`(-> (host java.lang.Integer) (host java.lang.Long))`

##### (i2s value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Short
```
`(-> (host java.lang.Integer) (host java.lang.Short))`

##### (l2b value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Byte
```
`(-> (host java.lang.Long) (host java.lang.Byte))`

##### (l2d value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Double
```
`(-> (host java.lang.Long) (host java.lang.Double))`

##### (l2f value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Float
```
`(-> (host java.lang.Long) (host java.lang.Float))`

##### (l2i value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Integer
```
`(-> (host java.lang.Long) (host java.lang.Integer))`

##### (l2s value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Short
```
`(-> (host java.lang.Long) (host java.lang.Short))`

##### (null? obj)
```
## Test for null object reference.
(null? (null))

## =>
true

(null? "YOLO")

## =>
false
```
`(-> (host java.lang.Object) lux;Bool)`

##### (resolve-class class)
```
## Given a potentially unqualified class name, qualifies it if necessary.
(resolve-class "String")

=>

## java.lang.String
```
`(-> lux;Text (lux;Lux lux;Text))`

##### (s2l value)
```
## Type converter.
## From:
java.lang.Short

## To:
java.lang.Long
```
`(-> (host java.lang.Short) (host java.lang.Long))`

# lux/lexer

### Types
##### Lexer
```
(type: (Lexer a)
  (-> lux;Text (lux/data/error;Error [lux;Text a])))
```



### Structs
##### Applicative&lt;Lexer&gt;
`(lux/control/applicative;Applicative Lexer)`

##### Functor&lt;Lexer&gt;
`(lux/control/functor;Functor Lexer)`

##### Monad&lt;Lexer&gt;
`(lux/control/monad;Monad Lexer)`

### Values
##### (&_ left right)
`(All [a b] (-> (Lexer a) (Lexer b) (Lexer a)))`

##### (_& left right)
`(All [a b] (-> (Lexer a) (Lexer b) (Lexer b)))`

##### alpha
```
Only lex alphabetic characters.
```
`(Lexer lux;Char)`

##### alpha-num
```
Only lex alphanumeric characters.
```
`(Lexer lux;Char)`

##### (alt left right)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Lexer a) (Lexer b) (Lexer (| a b))))`

##### any
```
Just returns the next character without applying any logic.
```
`(Lexer lux;Char)`

##### (assert message test)
```
Fails with the given message if the test is false.
```
`(-> lux;Text lux;Bool (Lexer lux;Unit))`

##### (at-least n p)
```
Lex at least N times.
```
`(All [a] (-> lux;Nat (Lexer a) (Lexer (lux;List a))))`

##### (at-most n p)
```
Lex at most N times.
```
`(All [a] (-> lux;Nat (Lexer a) (Lexer (lux;List a))))`

##### (between from to p)
```
Lex between N and M times.
```
`(All [a] (-> lux;Nat lux;Nat (Lexer a) (Lexer (lux;List a))))`

##### (char test)
```
Lex a character if it matches the given sample.
```
`(-> lux;Char (Lexer lux;Char))`

##### (char-range bottom top)
```
Only lex characters within a range.
```
`(-> lux;Char lux;Char (Lexer lux;Char))`

##### (codec codec lexer)
```
Lex a token by means of a codec.
```
`(All [a] (-> (lux/control/codec;Codec lux;Text a) (Lexer lux;Text) (Lexer a)))`

##### (default value lexer)
```
If the given lexer fails, this lexer will succeed with the provided value.
```
`(All [a] (-> a (Lexer a) (Lexer a)))`

##### digit
```
Only lex decimal characters.
```
`(Lexer lux;Char)`

##### (either left right)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Lexer a) (Lexer a) (Lexer a)))`

##### (enclosed [start end] lexer)
`(All [a] (-> [lux;Text lux;Text] (Lexer a) (Lexer a)))`

##### end
```
Ensure the lexer's input is empty.
```
`(Lexer lux;Unit)`

##### end?
```
Ask if the lexer's input is empty.
```
`(Lexer lux;Bool)`

##### (exactly n p)
```
Lex exactly N times.
```
`(All [a] (-> lux;Nat (Lexer a) (Lexer (lux;List a))))`

##### (fail message)
`(All [a] (-> lux;Text (Lexer a)))`

##### get-input
```
Get all of the remaining input (without consuming it).
```
`(Lexer lux;Text)`

##### hex-digit
```
Only lex hexadecimal digits.
```
`(Lexer lux;Char)`

##### lower
```
Only lex lowercase characters.
```
`(Lexer lux;Char)`

##### (many p)
```
1-or-more combinator.
```
`(All [a] (-> (Lexer a) (Lexer (lux;List a))))`

##### (many' p)
```
Lex many characters as a single continuous text.
```
`(-> (Lexer lux;Char) (Lexer lux;Text))`

##### (none-of options)
```
Only lex characters that aren't part of a piece of text.
```
`(-> lux;Text (Lexer lux;Char))`

##### (not p)
```
Produce a character if the lexer fails.
```
`(All [a] (-> (Lexer a) (Lexer lux;Char)))`

##### (not! p)
```
Ensure a lexer fails.
```
`(All [a] (-> (Lexer a) (Lexer lux;Unit)))`

##### oct-digit
```
Only lex octal characters.
```
`(Lexer lux;Char)`

##### (one-of options)
```
Only lex characters that are part of a piece of text.
```
`(-> lux;Text (Lexer lux;Char))`

##### (opt p)
```
Optionality combinator.
```
`(All [a] (-> (Lexer a) (Lexer (lux;Maybe a))))`

##### peek
```
Lex the next character (without consuming it from the input).
```
`(Lexer lux;Char)`

##### (run lexer input)
`(All [a] (-> (Lexer a) lux;Text (lux/data/error;Error a)))`

##### (run' lexer input)
`(All [a] (-> (Lexer a) lux;Text (lux/data/error;Error [lux;Text a])))`

##### (satisfies p)
```
Only lex characters that satisfy a predicate.
```
`(-> (-> lux;Char lux;Bool) (Lexer lux;Char))`

##### (sep-by sep lexer)
```
Apply a lexer multiple times, checking that a separator lexer succeeds between each time.
```
`(All [a b] (-> (Lexer b) (Lexer a) (Lexer (lux;List a))))`

##### (seq left right)
```
Sequencing combinator.
```
`(All [a b] (-> (Lexer a) (Lexer b) (Lexer [a b])))`

##### (some p)
```
0-or-more combinator.
```
`(All [a] (-> (Lexer a) (Lexer (lux;List a))))`

##### (some' p)
```
Lex some characters as a single continuous text.
```
`(-> (Lexer lux;Char) (Lexer lux;Text))`

##### space
```
Only lex white-space.
```
`(Lexer lux;Char)`

##### (text test)
```
Lex a text if it matches the given sample.
```
`(-> lux;Text (Lexer lux;Text))`

##### upper
```
Only lex uppercase characters.
```
`(Lexer lux;Char)`

# lux/macro



### Macros
##### expand
```
## Performs a macro-expansion and logs the resulting ASTs.
## You can either use the resulting ASTs, or omit them.
## By omitting them, this macro produces nothing (just like the lux;comment macro).
              (










expand                       (def: (foo bar baz)
                         (-> Int Int Int)
                         (i.+ bar baz)))
```

##### expand-all
```
## Performs a macro-expansion and logs the resulting ASTs.
## You can either use the resulting ASTs, or omit them.
## By omitting them, this macro produces nothing (just like the lux;comment macro).
              (











expand-all                       (def: (foo bar baz)
                         (-> Int Int Int)
                         (i.+ bar baz)))
```

##### expand-once
```
## Performs a macro-expansion and logs the resulting ASTs.
## You can either use the resulting ASTs, or omit them.
## By omitting them, this macro produces nothing (just like the lux;comment macro).
              (












expand-once                       (def: (foo bar baz)
                         (-> Int Int Int)
                         (i.+ bar baz)))
```





# lux/macro/ast





### Structs
##### Eq&lt;AST&gt;
`(lux/control/eq;Eq lux;AST)`

### Values
##### (bool x)
`(-> lux;Bool lux;AST)`

##### (char x)
`(-> lux;Char lux;AST)`

##### (form x)
`(-> (lux;List lux;AST) lux;AST)`

##### (frac x)
`(-> lux;Frac lux;AST)`

##### (int x)
`(-> lux;Int lux;AST)`

##### (local-symbol name)
```
Produces a local symbol (a symbol with no module prefix).
```
`(-> lux;Text lux;AST)`

##### (local-tag name)
```
Produces a local tag (a tag with no module prefix).
```
`(-> lux;Text lux;AST)`

##### (nat x)
`(-> lux;Nat lux;AST)`

##### (real x)
`(-> lux;Real lux;AST)`

##### (record x)
`(-> (lux;List [lux;AST lux;AST]) lux;AST)`

##### (replace original substitute ast)
```
Replaces all ASTs that look like 'original' with the 'substitute' in the given AST.
```
`(-> lux;AST lux;AST lux;AST lux;AST)`

##### (symbol x)
`(-> lux;Ident lux;AST)`

##### (tag x)
`(-> lux;Ident lux;AST)`

##### (text x)
`(-> lux;Text lux;AST)`

##### (to-text ast)
`(-> lux;AST lux;Text)`

##### (tuple x)
`(-> (lux;List lux;AST) lux;AST)`

# lux/macro/poly

### Types
##### Env
```
(type: Env
  (lux/data/struct/dict;Dict lux;Nat [lux;Type lux;AST]))
```

##### Matcher
```
(type: (Matcher a)
  (-> lux;Type (lux;Lux a)))
```

### Macros
##### derived:


##### poly:




### Values
##### apply
`(Matcher [lux;Type (lux;List lux;Type)])`

##### bool
`(Matcher lux;Unit)`

##### (bound env)
`(-> Env (Matcher lux;AST))`

##### char
`(Matcher lux;Unit)`

##### (extend-env [funcT funcA] type-vars env)
`(-> [lux;Type lux;AST] (lux;List [lux;Type lux;AST]) Env Env)`

##### frac
`(Matcher lux;Unit)`

##### func
`(Matcher [lux;Type lux;Type])`

##### func+
`(Matcher [(lux;List lux;Type) lux;Type])`

##### function
`(Matcher [(lux;List lux;AST) (lux;List lux;Type) lux;Type])`

##### (gen-type env converter type-fun tvars type)
`(-> Env (-> lux;AST lux;AST) lux;AST (lux;List lux;AST) lux;Type lux;AST)`

##### int
`(Matcher lux;Unit)`

##### list
`(Matcher lux;Type)`

##### maybe
`(Matcher lux;Type)`

##### nat
`(Matcher lux;Unit)`

##### polymorphic
`(Matcher [(lux;List lux;AST) lux;Type])`

##### primitive
`(Matcher lux;Type)`

##### prod
`(Matcher [lux;Type lux;Type])`

##### prod+
`(Matcher (lux;List lux;Type))`

##### real
`(Matcher lux;Unit)`

##### record
`(Matcher [(lux;List lux;AST) (lux;List [lux;Ident lux;Type])])`

##### (recur env)
`(-> Env (Matcher lux;AST))`

##### sum
`(Matcher [lux;Type lux;Type])`

##### sum+
`(Matcher (lux;List lux;Type))`

##### tagged
`(Matcher [(lux;List lux;Ident) lux;Type])`

##### text
`(Matcher lux;Unit)`

##### tuple
`(Matcher [(lux;List lux;AST) (lux;List lux;Type)])`

##### (type-var-indices num-vars)
`(-> lux;Nat (lux;List lux;Type))`

##### unit
`(Matcher lux;Unit)`

##### (var env var-id)
`(-> Env lux;Nat (Matcher lux;Unit))`

##### variant
`(Matcher [(lux;List lux;AST) (lux;List [lux;Ident lux;Type])])`

##### void
`(Matcher lux;Unit)`

# lux/macro/poly/eq



### Macros
##### Eq&lt;?&gt;






# lux/macro/poly/functor



### Macros
##### Functor&lt;?&gt;






# lux/macro/poly/text-encoder



### Macros
##### Codec&lt;Text,?&gt;::encode






# lux/macro/syntax

### Types
##### Syntax
A Lux AST syntax parser.
```
(type: (Syntax a)
  (-> (lux;List lux;AST) (lux/data/error;Error [(lux;List lux;AST) a])))
```

### Macros
##### syntax:
```
## A more advanced way to define macros than macro:.
## The inputs to the macro can be parsed in complex ways through the use of syntax parsers.
## The macro body is also (implicitly) run in the Monad<Lux>, to save some typing.
## Also, the compiler state can be accessed through the *compiler* binding.
(syntax: #export (object [#let [imports (class-imports *compiler*)]]
                   [#let [class-vars (list)]]
                   [super (opt (super-class-decl^ imports class-vars))]
                   [interfaces (tuple (some (super-class-decl^ imports class-vars)))]
                   [constructor-args (constructor-args^ imports class-vars)]
                   [methods (some (overriden-method-def^ imports))])
  (let [def-code ($_ Text/append "anon-class:"
                     (spaced (list (super-class-decl$ (lux;defaultobject-super-class super))
                                   (with-brackets (spaced (map super-class-decl$ interfaces)))
                                   (with-brackets (spaced (map constructor-arg$ constructor-args)))
                                   (with-brackets (spaced (map (method-def$ id) methods))))))]
    (wrap (list (` (lux;_lux_proc["jvm" (~ (lux/macro/ast;textdef-code))] []))))))
```

### Structs
##### Applicative&lt;Syntax&gt;
`(lux/control/applicative;Applicative Syntax)`

##### Functor&lt;Syntax&gt;
`(lux/control/functor;Functor Syntax)`

##### Monad&lt;Syntax&gt;
`(lux/control/monad;Monad Syntax)`

### Values
##### (alt p1 p2)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Syntax a) (Syntax b) (Syntax (| a b))))`

##### any
```
Just returns the next input without applying any logic.
```
`(Syntax lux;AST)`

##### (assert message test)
```
Fails with the given message if the test is false.
```
`(-> lux;Text lux;Bool (Syntax lux;Unit))`

##### (at-least n p)
```
Parse at least N times.
```
`(All [a] (-> lux;Nat (Syntax a) (Syntax (lux;List a))))`

##### (at-most n p)
```
Parse at most N times.
```
`(All [a] (-> lux;Nat (Syntax a) (Syntax (lux;List a))))`

##### (between from to p)
```
Parse between N and M times.
```
`(All [a] (-> lux;Nat lux;Nat (Syntax a) (Syntax (lux;List a))))`

##### bool
```
Parses the next bool input AST.
```
`(Syntax lux;Bool)`

##### (bool! v)
```
Ensures the given bool is the next input AST.
```
`(-> lux;Bool (Syntax lux;Unit))`

##### (bool? v)
```
Asks if the given bool is the next input AST.
```
`(-> lux;Bool (Syntax lux;Bool))`

##### char
```
Parses the next char input AST.
```
`(Syntax lux;Char)`

##### (char! v)
```
Ensures the given char is the next input AST.
```
`(-> lux;Char (Syntax lux;Unit))`

##### (char? v)
```
Asks if the given char is the next input AST.
```
`(-> lux;Char (Syntax lux;Bool))`

##### (default value parser)
```
If the given parser fails, returns the default value.
```
`(All [a] (-> a (Syntax a) (Syntax a)))`

##### (either pl pr)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Syntax a) (Syntax a) (Syntax a)))`

##### end
```
Ensures there are no more inputs.
```
`(Syntax lux;Unit)`

##### end?
```
Checks whether there are no more inputs.
```
`(Syntax lux;Bool)`

##### (exactly n p)
```
Parse exactly N times.
```
`(All [a] (-> lux;Nat (Syntax a) (Syntax (lux;List a))))`

##### (fail message)
`(All [a] (-> lux;Text (Syntax a)))`

##### (form p)
```
Parse inside the contents of a form as if they were the input ASTs.
```
`(All [a] (-> (Syntax a) (Syntax a)))`

##### frac
```
Parses the next frac input AST.
```
`(Syntax lux;Frac)`

##### (frac! v)
```
Ensures the given frac is the next input AST.
```
`(-> lux;Frac (Syntax lux;Unit))`

##### (frac? v)
```
Asks if the given frac is the next input AST.
```
`(-> lux;Frac (Syntax lux;Bool))`

##### int
```
Parses the next int input AST.
```
`(Syntax lux;Int)`

##### (int! v)
```
Ensures the given int is the next input AST.
```
`(-> lux;Int (Syntax lux;Unit))`

##### (int? v)
```
Asks if the given int is the next input AST.
```
`(-> lux;Int (Syntax lux;Bool))`

##### (local local-inputs syntax)
```
Run a syntax parser with the given list of inputs, instead of the real ones.
```
`(All [a] (-> (lux;List lux;AST) (Syntax a) (Syntax a)))`

##### local-symbol
```
Parse a local symbol (a symbol that has no module prefix).
```
`(Syntax lux;Text)`

##### local-tag
```
Parse a local tag (a tag that has no module prefix).
```
`(Syntax lux;Text)`

##### (many p)
```
1-or-more combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;List a))))`

##### nat
```
Parses the next nat input AST.
```
`(Syntax lux;Nat)`

##### (nat! v)
```
Ensures the given nat is the next input AST.
```
`(-> lux;Nat (Syntax lux;Unit))`

##### (nat? v)
```
Asks if the given nat is the next input AST.
```
`(-> lux;Nat (Syntax lux;Bool))`

##### neg-int
`(Syntax lux;Int)`

##### (not p)
`(All [a] (-> (Syntax a) (Syntax lux;Unit)))`

##### (on compiler action)
```
Run a Lux operation as if it was a Syntax parser.
```
`(All [a] (-> lux;Compiler (lux;Lux a) (Syntax a)))`

##### (opt p)
```
Optionality combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;Maybe a))))`

##### pos-int
`(Syntax lux;Int)`

##### real
```
Parses the next real input AST.
```
`(Syntax lux;Real)`

##### (real! v)
```
Ensures the given real is the next input AST.
```
`(-> lux;Real (Syntax lux;Unit))`

##### (real? v)
```
Asks if the given real is the next input AST.
```
`(-> lux;Real (Syntax lux;Bool))`

##### (record p)
```
Parse inside the contents of a record as if they were the input ASTs.
```
`(All [a] (-> (Syntax a) (Syntax a)))`

##### (run tokens p)
`(All [a] (-> (lux;List lux;AST) (Syntax a) (lux/data/error;Error [(lux;List lux;AST) a])))`

##### (sep-by sep p)
```
Parsers instances of 'p' that are separated by instances of 'sep'.
```
`(All [a b] (-> (Syntax b) (Syntax a) (Syntax (lux;List a))))`

##### (seq p1 p2)
```
Sequencing combinator.
```
`(All [a b] (-> (Syntax a) (Syntax b) (Syntax [a b])))`

##### (some p)
```
0-or-more combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;List a))))`

##### symbol
```
Parses the next symbol input AST.
```
`(Syntax lux;Ident)`

##### (symbol! v)
```
Ensures the given symbol is the next input AST.
```
`(-> lux;Ident (Syntax lux;Unit))`

##### (symbol? v)
```
Asks if the given symbol is the next input AST.
```
`(-> lux;Ident (Syntax lux;Bool))`

##### tag
```
Parses the next tag input AST.
```
`(Syntax lux;Ident)`

##### (tag! v)
```
Ensures the given tag is the next input AST.
```
`(-> lux;Ident (Syntax lux;Unit))`

##### (tag? v)
```
Asks if the given tag is the next input AST.
```
`(-> lux;Ident (Syntax lux;Bool))`

##### text
```
Parses the next text input AST.
```
`(Syntax lux;Text)`

##### (text! v)
```
Ensures the given text is the next input AST.
```
`(-> lux;Text (Syntax lux;Unit))`

##### (text? v)
```
Asks if the given text is the next input AST.
```
`(-> lux;Text (Syntax lux;Bool))`

##### (tuple p)
```
Parse inside the contents of a tuple as if they were the input ASTs.
```
`(All [a] (-> (Syntax a) (Syntax a)))`

# lux/macro/syntax/common

> Commons syntax parsers and generators.
> 
> The goal is to be able to reuse common syntax in macro definitions across libraries.

### Types
##### Decl
```
(type: Decl
  {# decl-name lux;Text
   # decl-args (lux;List lux;Text)})
```

##### Def-Syntax
```
(type: Def-Syntax
  {# def-name lux;Text
   # def-type (lux;Maybe lux;AST)
   # def-value lux;AST
   # def-anns (lux;List [lux;Ident lux;AST])
   # def-args (lux;List lux;Text)})
```

##### Export-Level
```
(type: Export-Level
  (# Exported lux;Unit)
  (# Hidden lux;Unit))
```





### Values
##### decl
```
## A parser for declaration syntax.
## Such as:
quux

(foo bar baz)
```
`(lux/macro/syntax;Syntax Decl)`

##### (def compiler)
```
A parser that first macro-expands and then analyses the input AST, to ensure it's a definition.
```
`(-> lux;Compiler (lux/macro/syntax;Syntax Def-Syntax))`

##### def-anns
```
Parser for the common annotations syntax used by def: statements.
```
`(lux/macro/syntax;Syntax (lux;List [lux;Ident lux;AST]))`

##### export-level
```
## A parser for export levels.
## Such as:
#export

#hidden
```
`(lux/macro/syntax;Syntax (lux;Maybe Export-Level))`

##### (gen-export-level ?el)
`(-> (lux;Maybe Export-Level) (lux;List lux;AST))`

##### type-params
```
Parser for the common type var/param used by many macros.
```
`(lux/macro/syntax;Syntax (lux;List lux;Text))`

##### typed-arg
```
Parser for the common typed-argument syntax used by many macros.
```
`(lux/macro/syntax;Syntax [lux;Text lux;AST])`

##### (typed-def compiler)
```
A parser for definitions that ensures the input syntax is typed.
```
`(-> lux;Compiler (lux/macro/syntax;Syntax Def-Syntax))`

# lux/math

> Common mathematical constants and functions.



### Macros
##### infix
```
## Infix math syntax.
(infix [x i.* 10])

(infix [[x i.+ y] i.* [x i.- y]])

(infix [[x n.< y] and [y n.< z]])

(infix [#and x n.< y n.< z])

(infix [(n.* +3 +9) gcd +450])

## The rules for infix syntax are simple.
## If you want your binary function to work well with it.
## Then take the argument to the right (y) as your first argument,
## and take the argument to the left (x) as your second argument.
```



### Values
##### (acos n)
`(-> lux;Real lux;Real)`

##### (asin n)
`(-> lux;Real lux;Real)`

##### (atan n)
`(-> lux;Real lux;Real)`

##### (atan2 param subject)
`(-> lux;Real lux;Real lux;Real)`

##### (cbrt n)
`(-> lux;Real lux;Real)`

##### (ceil n)
`(-> lux;Real lux;Real)`

##### (cos n)
`(-> lux;Real lux;Real)`

##### (cosh n)
`(-> lux;Real lux;Real)`

##### (degrees n)
`(-> lux;Real lux;Real)`

##### e
`lux;Real`

##### (exp n)
`(-> lux;Real lux;Real)`

##### (floor n)
`(-> lux;Real lux;Real)`

##### (gcd a b)
```
Greatest Common Divisor.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (lcm x y)
```
Least Common Multiple.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (log n)
`(-> lux;Real lux;Real)`

##### pi
`lux;Real`

##### (pow param subject)
`(-> lux;Real lux;Real lux;Real)`

##### (radians n)
`(-> lux;Real lux;Real)`

##### (round n)
`(-> lux;Real lux;Real)`

##### (sin n)
`(-> lux;Real lux;Real)`

##### (sinh n)
`(-> lux;Real lux;Real)`

##### (sqrt n)
`(-> lux;Real lux;Real)`

##### (tan n)
`(-> lux;Real lux;Real)`

##### (tanh n)
`(-> lux;Real lux;Real)`

##### tau
```
The same as 2*PI.
```
`lux;Real`

# lux/math/complex

> Complex arithmetic.

### Types
##### Complex
```
(type: Complex
  {# real lux;Real
   # imaginary lux;Real})
```

### Macros
##### complex
```
## Complex literals.
(complex real imaginary)

## The imaginary part can be omitted if it's 0.
(complex real)
```

### Structs
##### Codec&lt;Text,Complex&gt;
`(lux/control/codec;Codec lux;Text Complex)`

##### Eq&lt;Complex&gt;
`(lux/control/eq;Eq Complex)`

### Values
##### (acos input)
`(-> Complex Complex)`

##### (argument (^slots [#real #imaginary]))
`(-> Complex lux;Real)`

##### (asin input)
`(-> Complex Complex)`

##### (atan input)
`(-> Complex Complex)`

##### (c.* param input)
`(-> Complex Complex Complex)`

##### (c.*' param input)
`(-> lux;Real Complex Complex)`

##### (c.+ param input)
`(-> Complex Complex Complex)`

##### (c.- param input)
`(-> Complex Complex Complex)`

##### (c./ param input)
`(-> Complex Complex Complex)`

##### (c./' param subject)
`(-> lux;Real Complex Complex)`

##### (c.= param input)
`(-> Complex Complex lux;Bool)`

##### (c.abs subject)
`(-> Complex lux;Real)`

##### c.negate
`(-> Complex Complex)`

##### c.signum
`(-> Complex Complex)`

##### conjugate
`(-> Complex Complex)`

##### (cos subject)
`(-> Complex Complex)`

##### (cosh subject)
`(-> Complex Complex)`

##### (exp subject)
`(-> Complex Complex)`

##### i
`Complex`

##### (log subject)
`(-> Complex Complex)`

##### (nan? complex)
`(-> Complex lux;Bool)`

##### (nth-roots nth input)
`(-> lux;Nat Complex (lux;List Complex))`

##### one
`Complex`

##### (pow param input)
`(-> Complex Complex Complex)`

##### (pow' param input)
`(-> lux;Real Complex Complex)`

##### (reciprocal (^slots [#real #imaginary]))
`(-> Complex Complex)`

##### (sin subject)
`(-> Complex Complex)`

##### (sinh subject)
`(-> Complex Complex)`

##### (sqrt (^@ input (^slots [#real #imaginary])))
`(-> Complex Complex)`

##### (sqrt-1z input)
`(-> Complex Complex)`

##### (tan subject)
`(-> Complex Complex)`

##### (tanh subject)
`(-> Complex Complex)`

##### zero
`Complex`

# lux/math/ratio

> Rational arithmetic.

### Types
##### Ratio
```
(type: Ratio
  {# numerator lux;Nat
   # denominator lux;Nat})
```

### Macros
##### ratio
```
## Rational literals.
(ratio numerator denominator)

## The denominator can be omitted if it's 1.
(ratio numerator)
```

### Structs
##### Codec&lt;Text,Ratio&gt;
`(lux/control/codec;Codec lux;Text Ratio)`

##### Eq&lt;Ratio&gt;
`(lux/control/eq;Eq Ratio)`

##### Number&lt;Ratio&gt;
`(lux/control/number;Number Ratio)`

##### Ord&lt;Ratio&gt;
`(lux/control/ord;Ord Ratio)`

### Values
##### (q.% param input)
`(-> Ratio Ratio Ratio)`

##### (q.* param input)
`(-> Ratio Ratio Ratio)`

##### (q.+ param input)
`(-> Ratio Ratio Ratio)`

##### (q.- param input)
`(-> Ratio Ratio Ratio)`

##### (q./ param input)
`(-> Ratio Ratio Ratio)`

##### (q.&lt; param input)
`(-> Ratio Ratio lux;Bool)`

##### (q.&lt;= param input)
`(-> Ratio Ratio lux;Bool)`

##### (q.= param input)
`(-> Ratio Ratio lux;Bool)`

##### (q.&gt; param input)
`(-> Ratio Ratio lux;Bool)`

##### (q.&gt;= param input)
`(-> Ratio Ratio lux;Bool)`

##### (q.max left right)
`(-> Ratio Ratio Ratio)`

##### (q.min left right)
`(-> Ratio Ratio Ratio)`

# lux/math/simple

> Polymorphic arithmetic operators that work with all primitive numeric types, without requiring any prefixes.



### Macros
##### %


##### *


##### +


##### -


##### /


##### &lt;


##### &lt;=


##### =


##### &gt;


##### &gt;=


##### dec


##### even?


##### inc


##### max


##### min


##### odd?






# lux/pipe

> Composable extensions to the piping macro |> that enhance it with various abilities.



### Macros
##### !&gt;
```
## Loops for pipes.
## Both the testing and calculating steps are pipes and must be given inside tuples.
(|> 1
    (!> [(i.< 10)]
        [i.inc]))
```

##### %&gt;
```
## Monadic pipes.
## Each steps in the monadic computation is a pipe and must be given inside a tuple.
(|> 5
    (%> Id/Monad
        [(i.* 3)]
        [(i.+ 4)]
        [i.inc]))
```

##### &&gt;
```
## Parallel branching for pipes.
## Allows to run multiple pipelines for a value and gives you a tuple of the outputs.
(|> 5
    (&> [(i.* 10)]
        [i.dec (i./ 2)]
        [Int/encode]))

## Will become: [50 2 "5"]
```

##### ?&gt;
```
## Branching for pipes.
## Both the tests and the bodies are piped-code, and must be given inside a tuple.
## If a last else-pipe isn't given, the piped-argument will be used instead.
(|> 5
    (?> [i.even?] [(i.* 2)]
        [i.odd?] [(i.* 3)]
        [(_> -1)]))
```

##### @&gt;
```
## Gives a name to the piped-argument, within the given expression.
## If given no name, defaults to '@'.
(|> 5
    (@> X [(i.+ X X)]))

(|> 5
    (@> [(i.+ @ @)]))
```

##### _&gt;
```
## Ignores the piped argument, and begins a new pipe.
(|> 20
    (i.* 3)
    (i.+ 4)
    (_> 0 i.inc))
```

##### case&gt;
```
## Pattern-matching for pipes.
## The bodies of each branch are NOT pipes; just regular values.
(|> 5
    (case> 0 "zero"
           1 "one"
           2 "two"
           3 "three"
           4 "four"
           5 "five"
           6 "six"
           7 "seven"
           8 "eight"
           9 "nine"
           _ "???"))
```

##### ~&gt;
```
## Non-updating pipes.
## Will generate piped computations, but their results won't be used in the larger scope.
(|> 5
    (~> [int-to-nat %n log!])
    (i.* 10))
```





# lux/random

> Pseudo-random number generation (PRNG) algorithms.

### Types
##### PRNG
An abstract way to represent any PRNG.
```
(type: #rec PRNG
  (-> lux;Unit [PRNG lux;Nat]))
```

##### Random
A producer of random values based on a PRNG.
```
(type: (Random a)
  (-> PRNG [PRNG a]))
```



### Structs
##### Applicative&lt;Random&gt;
`(lux/control/applicative;Applicative Random)`

##### Functor&lt;Random&gt;
`(lux/control/functor;Functor Random)`

##### Monad&lt;Random&gt;
`(lux/control/monad;Monad Random)`

### Values
##### (alt left right)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Random a) (Random b) (Random (| a b))))`

##### (array size value-gen)
`(All [a] (-> lux;Nat (Random a) (Random (lux/data/struct/array;Array a))))`

##### bool
`(Random lux;Bool)`

##### char
`(Random lux;Char)`

##### complex
`(Random lux/math/complex;Complex)`

##### (dict Hash&lt;a&gt; size key-gen value-gen)
`(All [a b] (-> (lux/control/hash;Hash a) lux;Nat (Random a) (Random b) (Random (lux/data/struct/dict;Dict a b))))`

##### (either left right)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Random a) (Random a) (Random a)))`

##### (filter pred gen)
```
Retries the generator until the output satisfies a predicate.
```
`(All [a] (-> (-> a lux;Bool) (Random a) (Random a)))`

##### frac
`(Random lux;Frac)`

##### int
`(Random lux;Int)`

##### (list size value-gen)
`(All [a] (-> lux;Nat (Random a) (Random (lux;List a))))`

##### (maybe value-gen)
`(All [a] (-> (Random a) (Random (lux;Maybe a))))`

##### nat
`(Random lux;Nat)`

##### (pcg-32 [inc seed])
```
An implementation of the PCG32 algorithm.

For more information, please see: http://www.pcg-random.org/
```
`(-> [lux;Nat lux;Nat] PRNG)`

##### (queue size value-gen)
`(All [a] (-> lux;Nat (Random a) (Random (lux/data/struct/queue;Queue a))))`

##### ratio
`(Random lux/math/ratio;Ratio)`

##### real
`(Random lux;Real)`

##### (rec gen)
```
A combinator for producing recursive random generators.
```
`(All [a] (-> (-> (Random a) (Random a)) (Random a)))`

##### (run prng calc)
`(All [a] (-> PRNG (Random a) [PRNG a]))`

##### (seq left right)
```
Sequencing combinator.
```
`(All [a b] (-> (Random a) (Random b) (Random [a b])))`

##### (set Hash&lt;a&gt; size value-gen)
`(All [a] (-> (lux/control/hash;Hash a) lux;Nat (Random a) (Random (lux/data/struct/set;Set a))))`

##### (shuffle seed vector)
```
Shuffle a vector randomly based on a seed value.
```
`(All [a] (-> lux;Nat (lux/data/struct/vector;Vector a) (lux/data/struct/vector;Vector a)))`

##### (stack size value-gen)
`(All [a] (-> lux;Nat (Random a) (Random (lux/data/struct/stack;Stack a))))`

##### (text size)
`(-> lux;Nat (Random lux;Text))`

##### (text' char-gen size)
`(-> (Random lux;Char) lux;Nat (Random lux;Text))`

##### (vector size value-gen)
`(All [a] (-> lux;Nat (Random a) (Random (lux/data/struct/vector;Vector a))))`

##### (xoroshiro-128+ [s0 s1])
```
An implementation of the Xoroshiro128+ algorithm.

For more information, please see: http://xoroshiro.di.unimi.it/
```
`(-> [lux;Nat lux;Nat] PRNG)`

# lux/regex



### Macros
##### regex
```
## Create lexers using regular-expression syntax.
## For example:
## Literals
(regex "a")

## Wildcards
(regex ".")

## Escaping
(regex "\\.")

## Character classes
(regex "\\d")

(regex "\\p{Lower}")

(regex "[abc]")

(regex "[a-z]")

(regex "[a-zA-Z]")

(regex "[a-z&&[def]]")

## Negation
(regex "[^abc]")

(regex "[^a-z]")

(regex "[^a-zA-Z]")

(regex "[a-z&&[^bc]]")

(regex "[a-z&&[^m-p]]")

## Combinations
(regex "aa")

(regex "a?")

(regex "a*")

(regex "a+")

## Specific amounts
(regex "a{2}")

## At least
(regex "a{1,}")

## At most
(regex "a{,1}")

## Between
(regex "a{1,2}")

## Groups
(regex "a(.)c")

(regex "a(b+)c")

(regex "(\\d{3})-(\\d{3})-(\\d{4})")

(regex "(\\d{3})-(?:\\d{3})-(\\d{4})")

(regex "(?<code>\\d{3})-\\k<code>-(\\d{4})")

(regex "(?<code>\\d{3})-\\k<code>-(\\d{4})-\\0")

(regex "(\\d{3})-((\\d{3})-(\\d{4}))")

## Alternation
(regex "a|b")

(regex "a(.)(.)|b(.)(.)")
```





# lux/test

> Tools for unit & property-based/generative testing.

### Types
##### Seed
The seed value used for random testing (if that feature is used).
```
(type: Seed
  lux;Nat)
```

##### Test
Tests are asynchronous process which may fail.
```
(type: Test
  (lux/concurrency/promise;Promise (lux/data/error;Error lux;Unit)))
```

### Macros
##### run
```
## Runs all the tests defined on the current module, and in all imported modules.
(run)
```

##### test:
```
## Macro for definint tests.
(test: "Simple macros and constructs"
  ($_ seq
      (assert "Can write easy loops for iterative programming."
              (i.= 1000
                   (loop [counter 0
                          value 1]
                     (if (i.< 3 counter)
                       (recur (i.inc counter) (i.* 10 value))
                       value))))

      (assert "Can create lists easily through macros."
              (and (case (list 1 2 3)
                     (#lux;Cons1 (#lux;Cons2 (#lux;Cons3 #lux;Nil)))
                     true

                     _
                     false)

                   (case (list& 1 2 3 (list 4 5 6))
                     (#lux;Cons1 (#lux;Cons2 (#lux;Cons3 (#lux;Cons4 (#lux;Cons5 (#lux;Cons6 #lux;Nil))))))
                     true

                     _
                     false)))

      (assert "Can have defaults for Maybe values."
              (and (is "yolo" (default "yolo"
                                #lux;None))

                   (is "lol" (default "yolo"
                               (#lux;Some"lol")))))))

## Also works with random generation of values for property-based testing.
(test: "Addition & Substraction"
  [x (:: @ map <prep> rand-gen)
   y (:: @ map <prep> rand-gen)]
  (assert ""
          (and (|> x (- y) (+ y) (= x))
               (|> x (+ y) (- y) (= x)))))

## By default, random tests will be tried 100 times, you can specify the amount you want:
(test: "Addition & Substraction"
  #times +1234
  [x (:: @ map <prep> rand-gen)
   y (:: @ map <prep> rand-gen)]
  (assert ""
          (and (|> x (- y) (+ y) (= x))
               (|> x (+ y) (- y) (= x)))))

## If a test fails, you'll be shown a seed that you can then use to reproduce a failing scenario.
(test: "Addition & Substraction"
  #seed +987654321
  [x (:: @ map <prep> rand-gen)
   y (:: @ map <prep> rand-gen)]
  (assert ""
          (and (|> x (- y) (+ y) (= x))
               (|> x (+ y) (- y) (= x)))))
```



### Values
##### (alt left right)
```
Alternative combinator.
```
`(-> Test Test Test)`

##### (assert message condition)
```
Check that a condition is true, and fail with the given message otherwise.
```
`(-> lux;Text lux;Bool Test)`

##### (fail message)
`(All [a] (-> lux;Text Test))`

##### (seq left right)
```
Sequencing combinator.
```
`(-> Test Test Test)`

# lux/type

> Basic functionality for working with types.





### Structs
##### Eq&lt;Type&gt;
`(lux/control/eq;Eq lux;Type)`

### Values
##### (application quant params)
`(-> lux;Type (lux;List lux;Type) lux;Type)`

##### (apply-type type-func param)
`(-> lux;Type lux;Type (lux;Maybe lux;Type))`

##### (exq size body)
`(-> lux;Nat lux;Type lux;Type)`

##### (flatten-application type)
`(-> lux;Type [lux;Type (lux;List lux;Type)])`

##### (flatten-exq type)
`(-> lux;Type [lux;Nat lux;Type])`

##### (flatten-function type)
`(-> lux;Type [(lux;List lux;Type) lux;Type])`

##### (flatten-tuple type)
`(-> lux;Type (lux;List lux;Type))`

##### (flatten-univq type)
`(-> lux;Type [lux;Nat lux;Type])`

##### (flatten-variant type)
`(-> lux;Type (lux;List lux;Type))`

##### (function inputs output)
`(-> (lux;List lux;Type) lux;Type lux;Type)`

##### (to-ast type)
`(-> lux;Type lux;AST)`

##### (to-text type)
`(-> lux;Type lux;Text)`

##### (tuple types)
`(-> (lux;List lux;Type) lux;Type)`

##### (un-alias type)
`(-> lux;Type lux;Type)`

##### (un-name type)
`(-> lux;Type lux;Type)`

##### (univq size body)
`(-> lux;Nat lux;Type lux;Type)`

##### (variant types)
`(-> (lux;List lux;Type) lux;Type)`

# lux/type/auto



### Macros
##### :::
```
## Automatic structure selection (for type-class style polymorphism).
## This feature layers type-class style polymorphism on top of Lux's signatures and structures.
## When calling a polymorphic function, or using a polymorphic constant,
## this macro will check the types of the arguments, and the expected type for the whole expression
## and it will search in the local scope, the module's scope and the imports' scope
## in order to find suitable structures to satisfy those requirements.
## If a single alternative is found, that one will be used automatically.
## If no alternative is found, or if more than one alternative is found (ambiguity)
## a compile-time error will be raised, to alert the user.
## Examples:
## Nat equality
(:: lux/data/number;Eq<Nat>= x y)

(::: = x y)

## Can optionally add the prefix of the module where the signature was defined.
(::: lux/control/eq;=x y)

## (List Nat) equality
(::: =
     (lux/data/struct/list;n.range+1 +10)
     (lux/data/struct/list;n.range+1 +10))

## Functor map
(::: map n.inc (lux/data/struct/list;n.range+0 +9))

## Caveat emptor: You need to make sure to import the module of any structure you want to use.
## Otherwise, this macro won't find it.
```





# lux/type/check

> Type-checking functionality.
> 
> Very useful for writing advanced macros.

### Types
##### Check
```
(type: (Check a)
  (-> Context (lux/data/error;Error [Context a])))
```

##### Context
```
(type: Context
  {# var-counter Id
   # ex-counter Id
   # bindings (lux/data/struct/dict;Dict Id (lux;Maybe lux;Type))
   # fixpoints Fixpoints})
```

##### Fixpoints
```
(type: Fixpoints
  (lux;List [[lux;Type lux;Type] lux;Bool]))
```

##### Id
```
(type: Id
  lux;Nat)
```



### Structs
##### Applicative&lt;Check&gt;
`(lux/control/applicative;Applicative Check)`

##### Functor&lt;Check&gt;
`(lux/control/functor;Functor Check)`

##### Monad&lt;Check&gt;
`(lux/control/monad;Monad Check)`

### Values
##### (check expected actual)
```
Type-check to ensure that the 'expected' type subsumes the 'actual' type.
```
`(-> lux;Type lux;Type (Check lux;Unit))`

##### (checks? expected actual)
```
A simple type-checking function that just returns a yes/no answer.
```
`(-> lux;Type lux;Type lux;Bool)`

##### (clear-var id)
`(-> Id (Check lux;Unit))`

##### create-var
`(Check [Id lux;Type])`

##### (delete-var id)
`(-> Id (Check lux;Unit))`

##### existential
```
A producer of existential types.
```
`(Check [Id lux;Type])`

##### (fail message)
`(All [a] (-> lux;Text (Check a)))`

##### fresh-context
`Context`

##### get-context
`(Check Context)`

##### (read-var id)
`(-> Id (Check lux;Type))`

##### (run context proc)
`(All [a] (-> Context (Check a) (lux/data/error;Error a)))`

##### (with-var k)
`(All [a] (-> (-> [Id lux;Type] (Check a)) (Check a)))`

##### (write-var id type)
`(-> Id lux;Type (Check lux;Unit))`
