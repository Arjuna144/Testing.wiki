# lux

### Types
##### AST
The type of AST nodes for Lux syntax.
```
(type: AST
  (Meta Cursor (AST' (Meta Cursor))))
```

##### AST'
```
(type: (AST' w)
  (# BoolS Bool)
  (# NatS Nat)
  (# IntS Int)
  (# FracS Frac)
  (# RealS Real)
  (# CharS Char)
  (# TextS Text)
  (# SymbolS Ident)
  (# TagS Ident)
  (# FormS (List (w (AST' w))))
  (# TupleS (List (w (AST' w))))
  (# RecordS (List [(w (AST' w)) (w (AST' w))])))
```

##### Analysis
```
(type: Analysis
  (Meta [Type Cursor] Void))
```

##### Ann-Value
The value of an individual annotation.
```
(type: #rec Ann-Value
  (# BoolM Bool)
  (# NatM Nat)
  (# IntM Int)
  (# FracM Frac)
  (# RealM Real)
  (# CharM Char)
  (# TextM Text)
  (# IdentM Ident)
  (# ListM (List Ann-Value))
  (# DictM (List [Text Ann-Value])))
```

##### Anns
A set of annotations associated with a definition.
```
(type: Anns
  (List [Ident Ann-Value]))
```

##### Bindings
```
(type: (Bindings k v)
  {# counter Nat
   # mappings (List [k v])})
```

##### Bool
Your standard, run-of-the-mill boolean values.
```
(type: Bool
  (host java.lang.Boolean))
```

##### Bottom
The type of things whose type is unknown or undefined.

Useful for expressions that cause errors or other "extraordinary" conditions.
```
(type: Bottom
  (All [a] a))
```

##### Char
Your standard, run-of-the-mill character values.
```
(type: Char
  (host java.lang.Character))
```

##### Compiler
Represents the state of the Lux compiler during a run.

It is provided to macros during their invocation, so they can access compiler data.

Caveat emptor: Avoid fiddling with it, unless you know what you're doing.
```
(type: Compiler
  {# info Compiler-Info
   # source Source
   # cursor Cursor
   # modules (List [Text Module])
   # scopes (List Scope)
   # type-vars (Bindings Nat (Maybe Type))
   # expected (Maybe Type)
   # seed Nat
   # scope-type-vars (List Nat)
   # host Void})
```

##### Compiler-Info
Information about the current version and type of compiler that is running.
```
(type: Compiler-Info
  {# compiler-name Text
   # compiler-version Text
   # compiler-mode Compiler-Mode})
```

##### Compiler-Mode
A sign that shows the conditions under which the compiler is running.
```
(type: Compiler-Mode
  # Release
  # Debug
  # Eval
  # REPL)
```

##### Cursor
Cursors are for specifying the location of AST nodes in Lux files during compilation.
```
(type: Cursor
  {# module Text
   # line Int
   # column Int})
```

##### Def
Represents all the data associated with a definition: its type, its annotations, and its value.
```
(type: Def
  [Type Anns Void])
```

##### Either
A choice between two values of different types.
```
(type: (Either l r)
  (# Left l)
  (# Right r))
```

##### Frac
Fractional numbers that live in the interval [0,1).

Useful for probability, and other domains that work within that interval.
```
(type: Frac
  (host #Frac))
```

##### Ident
An identifier.

It is used as part of Lux syntax to represent symbols and tags.
```
(type: Ident
  [Text Text])
```

##### Int
Your standard, run-of-the-mill integer numbers.
```
(type: Int
  (host java.lang.Long))
```

##### List
A potentially empty list of values.
```
(type: (List a)
  # Nil
  (# Cons a (List a)))
```

##### Lux
Computations that can have access to the state of the compiler.

These computations may fail, or modify the state of the compiler.
```
(type: (Lux a)
  (-> Compiler (Either Text [Compiler a])))
```

##### Macro
Functions that run at compile-time and allow you to transform and extend the language in powerful ways.
```
(type: Macro
  (-> (List AST) (Lux (List AST))))
```

##### Maybe
A potentially missing value.
```
(type: (Maybe a)
  # None
  (# Some a))
```

##### Meta
The type of things that can have meta-data of arbitrary types.
```
(type: (Meta m v)
  {# meta m
   # datum v})
```

##### Module
All the information contained within a Lux module.
```
(type: Module
  {# module-hash Int
   # module-aliases (List [Text Text])
   # defs (List [Text Def])
   # imports (List Text)
   # tags (List [Text Nat (List Ident) Bool Type])
   # types (List [Text (List Ident) Bool Type])
   # module-anns Anns})
```

##### Nat
Natural numbers (unsigned integers).

They start at zero (+0) and extend in the positive direction.
```
(type: Nat
  (host #Nat))
```

##### Real
Your standard, run-of-the-mill floating-point numbers.
```
(type: Real
  (host java.lang.Double))
```

##### Scope
```
(type: Scope
  {# name (List Text)
   # inner-closures Int
   # locals (Bindings Text Analysis)
   # closure (Bindings Text Analysis)})
```

##### Source
```
(type: Source
  (List (Meta Cursor Text)))
```

##### Text
Your standard, run-of-the-mill string values.
```
(type: Text
  (host java.lang.String))
```

##### Top
The type of things whose type doesn't matter.

It can be used to write functions or data-structures that can take, or return, anything.
```
(type: Top
  (Ex [a] a))
```

##### Type
This type represents the data-structures that are used to specify types themselves.
```
(type: #rec Type
  (# HostT Text (List Type))
  # VoidT
  # UnitT
  (# SumT Type Type)
  (# ProdT Type Type)
  (# LambdaT Type Type)
  (# BoundT Nat)
  (# VarT Nat)
  (# ExT Nat)
  (# UnivQ (List Type) Type)
  (# ExQ (List Type) Type)
  (# AppT Type Type)
  (# NamedT Ident Type))
```

##### Unit
An unusual type that only possesses a single value: []
```
(type: Unit
  Unit)
```

##### Void
An unusual type that possesses no value, and thus can't be instantiated.
```
(type: Void
  Void)
```

### Macros
##### $
```
## Allows you to refer to the type-variables in a polymorphic function's type, by their index.
## In the example below, +0 corresponds to the 'a' variable.
(def: #export (from-list list)
  (All [a] (-> (List a) (Vector a)))
  (List/fold add
             (: (Vector ($ +0))
                empty)
             list))
```

##### $_
```
## Right-association for the application of binary functions over variadic arguments.
($_ Text/append "Hello, " name ".\nHow are you?")

## =>
(Text/append "Hello, " (Text/append name ".\nHow are you?"))
```

##### &
```
## Tuple types:
(& Text Int Bool)

## The empty tuple, a.k.a. Unit.
(&)
```

##### '
```
## Quotation as a macro.
(' "YOLO")
```

##### -&gt;
```
## Function types:
(-> Int Int Int)

## This is the type of a function that takes 2 Ints and returns an Int.
```

##### :
```
## The type-annotation macro.
(: (List Int) (list 1 2 3))
```

##### :!
```
## The type-coercion macro.
(:! Dinosaur (list 1 2 3))
```

##### :!!
```
## Coerces the given expression to the type of whatever is expected.
(: Dinosaur (:!! (list 1 2 3)))
```

##### ::
```
## Allows accessing the value of a structure's member.
(:: Codec<Text,Int> encode)

## Also allows using that value as a function.
(:: Codec<Text,Int> encode 123)
```

##### &lt;|
```
## Reverse piping macro.
(<| (fold Text/append "") (interpose " ") (map ->Text) elems)

## =>
(fold Text/append ""
      (interpose " "
                 (map ->Text elems)))
```

##### @post
```
## Post-conditions.
## Given a predicate and an expression to run, evaluates the expression and then tests the output with the predicate.
## If the predicate returns true, returns the value of the expression.
## Otherwise, an error is raised.
(@post i.even?
       (i.+ 2 2))
```

##### @pre
```
## Pre-conditions.
## Given a test and an expression to run, only runs the expression if the test passes.
## Otherwise, an error is raised.
(@pre (i.= 4 (i.+ 2 2))
      (foo 123 456 789))
```

##### All
```
## Universal quantification.
(All [a]
  (-> a a))

## A name can be provided, to specify a recursive type.
(All List [a]
  (| Unit
     [a (List a)]))
```

##### Ex
```
## Existential quantification.
(Ex [a]
  [(Codec Text a)
   a])

## A name can be provided, to specify a recursive type.
(Ex Self [a]
  [(Codec Text a)
   a
   (List (Self a))])
```

##### Rec
```
## Parameter-less recursive types.
## A name has to be given to the whole type, to use it within it's body.
(Rec Self
  [Int (List Self)])
```

##### ^
```
## Macro-expanding patterns.
## It's a special macro meant to be used with 'case'.
(case (: (List Int) (list 1 2 3))
  (^ (list x y z))
  (#Some ($_ i.* x y z))

  _
  #None)
```

##### ^=&gt;
```
## Multi-level pattern matching.
## Useful in situations where the result of a branch depends on further refinements on the values being matched.
## For example:
(case (split (size static) uri)
  (^=> (#lux;Some[chunk uri']) [(Text/= static chunk) true])
  (match-uri endpoint? parts' uri')

  _
  (#lux;Left(format "Static part " (%t static) " doesn't match URI: " uri)))

## Short-cuts can be taken when using boolean tests.
## The example above can be rewritten as...
(case (split (size static) uri)
  (^=> (#lux;Some[chunk uri']) (Text/= static chunk))
  (match-uri endpoint? parts' uri')

  _
  (#lux;Left(format "Static part " (%t static) " doesn't match URI: " uri)))
```

##### ^@
```
## Allows you to simultaneously bind and de-structure a value.
(def: (hash (^@ set [Hash<a> _]))
  (List/fold (lambda [elem acc] (n.+ (:: Hash<a> hash elem) acc))
             +0
             (to-list set)))
```

##### ^open
```
## Same as the "open" macro, but meant to be used as a pattern-matching macro for generating local bindings.
## Can optionally take a "prefix" text for the generated local bindings.
(def: #export (range (^open) from to)
  (All [a] (-> (Enum a) a a (List a)))
  (range' <= succ from to))
```

##### ^or
```
## Or-patterns.
## It's a special macro meant to be used with 'case'.
(type: Weekday
  #Monday
  #Tuesday
  #Wednesday
  #Thursday
  #Friday
  #Saturday
  #Sunday)

(def: (weekend? day)
  (-> Weekday Bool)
  (case day
    (^or #Saturday #Sunday)
    true

    _
    false))
```

##### ^slots
```
## Allows you to extract record members as local variables with the same names.
## For example:
(let [(^slots [#foo #bar #baz]) quux]
  (f foo bar baz))
```

##### ^template
```
## It's similar to do-template, but meant to be used during pattern-matching.
(def: (beta-reduce env type)
  (-> (List Type) Type Type)
  (case type
    (#;HostT name params)
    (#;HostT name (List/map (beta-reduce env) params))

    (^template [<tag>]
      (<tag> left right)
      (<tag> (beta-reduce env left) (beta-reduce env right)))
    ([#;SumT] [#;ProdT])

    (^template [<tag>]
      (<tag> left right)
      (<tag> (beta-reduce env left) (beta-reduce env right)))
    ([#;LambdaT]
     [#;AppT])

    (^template [<tag>]
      (<tag> old-env def)
      (case old-env
        #;Nil
        (<tag> env def)

        _
        type))
    ([#;UnivQ]
     [#;ExQ])

    (#;BoundT idx)
    (default type (list;at idx env))

    _
    type
    ))
```

##### ^|&gt;
```
## Pipes the value being pattern-matched against prior to binding it to a variable.
(case input
  (^|> value [n.inc (n.% +10) (n.max +1)])
  (foo value))
```

##### ^~
```
## Use global defs with simple values, such as text, int, real, bool and char, in place of literals in patterns.
## The definitions must be properly-qualified (though you may use one of the short-cuts Lux provides).
(def: (empty?' node)
  (All [K V] (-> (Node K V) Bool))
  (case node
    (^~ (#Base lux;clean-bitmap_))
    true

    _
    false))
```

##### _$
```
## Left-association for the application of binary functions over variadic arguments.
(_$ Text/append "Hello, " name ".\nHow are you?")

## =>
(Text/append (Text/append "Hello, " name) ".\nHow are you?")
```

##### `
```
## Hygienic quasi-quotation as a macro. Unquote (~) and unquote-splice (~@) must also be used as forms.
## All unprefixed macros will receive their parent module's prefix if imported; otherwise will receive the prefix of the module on which the quasi-quote is being used.
(` (def: (~ name)
     (lambda [(~@ args)]
       (~ body))))
```

##### `'
```
## Unhygienic quasi-quotation as a macro. Unquote (~) and unquote-splice (~@) must also be used as forms.
(`' (def: (~ name)
      (lambda [(~@ args)]
        (~ body))))
```

##### and
```
Short-circuiting "and".
(and true false true) ## => false
```

##### case
```
## The pattern-matching macro.
## Allows the usage of macros within the patterns to provide custom syntax.
(case (: (List Int) (list 1 2 3))
  (#Cons x (#Cons y (#Cons z #Nil)))
  (#Some ($_ i.* x y z))

  _
  #None)
```

##### comment
```
## Throws away any code given to it.
## Great for commenting-out code, while retaining syntax high-lighting and formatting in your text editor.
(comment 1 2 3 4)
```

##### cond
```
## Branching structures with multiple test conditions.
(cond (n.even? num) "even"
      (n.odd? num) "odd"
      ## else-branch
      "???")
```

##### def:
```
## Defines global constants/functions.
(def: (rejoin-pair pair)
  (-> [AST AST] (List AST))
  (let [[left right] pair]
    (list left right)))

(def: branching-exponent
  Int
  5)
```

##### default
```
## Allows you to provide a default value that will be used
## if a (Maybe x) value turns out to be #;None.
(default 20 (#;Some 10)) => 10

(default 20 #;None) => 20
```

##### do-template
```
## By specifying a pattern (with holes), and the input data to fill those holes, repeats the pattern as many times as necessary.
(do-template [<name> <diff>]
             [(def: #export <name>
                (-> Int Int)
                (i.+ <diff>))]

             [i.inc  1]
             [i.dec -1])
```

##### doc
```
## Creates code documentation, embedding text as comments and properly formatting the forms it's being given.

## For Example:
(doc "Allows arbitrary looping, using the \"recur\" form to re-start the loop.
      Can be used in monadic code to create monadic loops."
     (loop [count 0
            x init]
       (if (< 10 count)
         (recur (i.inc count) (f x))
         x)))
```

##### exec
```
## Sequential execution of expressions (great for side-effects).
(exec
  (log! "#1")
  (log! "#2")
  (log! "#3")
  "YOLO")
```

##### get@
```
## Accesses the value of a record at a given tag.
(get@ #field my-record)

## Can also work with multiple levels of nesting:
(get@ [#foo #bar #baz] my-record)

## And, if only the slot/path is given, generates an
## accessor function:
(let [getter (get@ [#foo #bar #baz])]
  (getter my-record))
```

##### host
```
## Macro to treat host-types as Lux-types.
(host java.lang.Object)

(host java.util.List [java.lang.Long])
```

##### ident-for
```
## Given a symbol or a tag, gives back a 2 tuple with the prefix and name parts, both as Text.
(ident-for #lux;doc)

## =>
["lux" "doc"]
```

##### if
```
Picks which expression to evaluate based on a boolean test value.

(if true
  "Oh, yeah!"
  "Aw hell naw!")

== "Oh, yeah!"
```

##### lambda
```
## Syntax for creating functions.
## Allows for giving the function itself a name, for the sake of recursion.
(: (All [a b] (-> a b a))
   (lambda [x y] x))

(: (All [a b] (-> a b a))
   (lambda const [x y] x))
```

##### let
```
## Creates local bindings.
## Can (optionally) use pattern-matching macros when binding.
(let [x (foo bar)
      y (baz quux)]
  (op x y))
```

##### let%
```
## Controlled macro-expansion.
## Bind an arbitraty number of ASTs resulting from macro-expansion to local bindings.
## Wherever a binding appears, the bound ASTs will be spliced in there.
(test: "AST operations & structures"
  (let% [<tests> (do-template [<expr> <text> <pattern>]
                   [(compare <pattern> <expr>)
                    (compare <text> (:: AST/encode show <expr>))
                    (compare true (:: Eq<AST> = <expr> <expr>))]

                   [(bool true)                             "true"       [["" -1 -1] (#lux;BoolStrue)]]
                   [(bool false)                            "false"      [_ (#lux;BoolSfalse)]]
                   [(int 123)                               "123"        [_ (#lux;IntS123)]]
                   [(real 123.0)                            "123.0"      [_ (#lux;RealS123.0)]]
                   [(char #"\n")                            "#\\"\\n\\"" [_ (#lux;CharS#"\n")]]
                   [(text "\\n")                            "\\"\\n\\""  [_ (#lux;TextS"\\n")]]
                   [(tag ["yolo" "lol"])                    "#yolo;lol"  [_ (#lux;TagS["yolo" "lol"])]]
                   [(symbol ["yolo" "lol"])                 "yolo;lol"   [_ (#lux;SymbolS["yolo" "lol"])]]
                   [(form (list (bool true) (int 123)))     "(true 123)" (^ [_ (#lux;FormS(list [_ (#lux;BoolStrue)] [_ (#lux;IntS123)]))])]
                   [(tuple (list (bool true) (int 123)))    "[true 123]" (^ [_ (#lux;TupleS(list [_ (#lux;BoolStrue)] [_ (#lux;IntS123)]))])]
                   [(record (list [(bool true) (int 123)])) "{true 123}" (^ [_ (#lux;RecordS(list [[_ (#lux;BoolStrue)] [_ (#lux;IntS123)]]))])]
                   [(local-tag "lol")                       "#lol"       [_ (#lux;TagS["" "lol"])]]
                   [(local-symbol "lol")                    "lol"        [_ (#lux;SymbolS["" "lol"])]])]

    (test-all <tests>)))
```

##### list
```
## List-construction macro.
(list 1 2 3)
```

##### list&
```
## List-construction macro, with the last element being a tail-list.
## In other words, this macro prepends elements to another list.
(list& 1 2 3 (list 4 5 6))
```

##### loop
```
## Allows arbitrary looping, using the "recur" form to re-start the loop.
## Can be used in monadic code to create monadic loops.
(loop [count 0
       x init]
  (if (< 10 count)
    (recur (i.inc count) (f x))
    x))
```

##### macro:
```
Macro-definition macro.

(macro: #export (ident-for tokens)
  (case tokens
    (^template [<tag>]
     (^ (list [_ (<tag> [prefix name])]))
     (return (list (` [(~ (text$ prefix)) (~ (text$ name))]))))
    ([#;SymbolS] [#;TagS])

    _
    (fail "Wrong syntax for ident-for")))
```

##### module:
```
Module-definition macro.

Can take optional annotations and allows the specification of modules to import.

## Examples
(;module: {#;doc "Some documentation..."}
  lux
  (lux (control (monad #as M #refer #all))
       (data (text #open ("Text/" Monoid<Text>))
             (struct (list #open ("List/" Monad<List>)))
             maybe
             (ident #open ("Ident/" Codec<Text,Ident>)))
       meta
       (macro ast))
  (.. (type #open ("" Eq<Type>))))

(;module: {#;doc "Some documentation..."}
  lux
  (lux (control ["M" monad #*])
       (data [text "Text/" Monoid<Text>]
             (struct [list "List/" Monad<List>])
             maybe
             [ident "Ident/" Codec<Text,Ident>])
       meta
       (macro ast))
  (.. [type "" Eq<Type>]))
```

##### open
```
## Opens a structure and generates a definition for each of its members (including nested members).
## For example:
(open Number<Int> "i:")
## Will generate:
(def: i:+ (:: Number<Int> +))
(def: i:- (:: Number<Int> -))
(def: i:* (:: Number<Int> *))
...
```

##### or
```
Short-circuiting "or".
(or true false true) ## => true
```

##### set@
```
## Sets the value of a record at a given tag.
(set@ #name "Lux" lang)

## Can also work with multiple levels of nesting:
(set@ [#foo #bar #baz] value my-record)

## And, if only the slot/path and (optionally) the value are given, generates a
## mutator function:
(let [setter (set@ [#foo #bar #baz] value)]
  (setter my-record))

(let [setter (set@ [#foo #bar #baz])]
  (setter value my-record))
```

##### sig:
```
## Definition of signatures ala ML.
(sig: #export (Ord a)
  (: (Eq a)
     eq)
  (: (-> a a Bool)
     <)
  (: (-> a a Bool)
     <=)
  (: (-> a a Bool)
     >)
  (: (-> a a Bool)
     >=))
```

##### struct
```
Not meant to be used directly. Prefer "struct:".
```

##### struct:
```
## Definition of structures ala ML.
(struct: #export Ord<Int> (Ord Int)
  (def: eq Eq<Int>)
  (def: (< test subject)
    (lux;< test subject))
  (def: (<= test subject)
    (or (lux;< test subject)
        (lux;= test subject)))
  (def: (lux;> test subject)
    (lux;> test subject))
  (def: (lux;>= test subject)
    (or (lux;> test subject)
        (lux;= test subject))))
```

##### template:
```
## Define macros in the style of do-template and ^template.
## For simple macros that don't need any fancy features.
(template: (square x)
  (i.* x x))
```

##### type
```
## Takes a type expression and returns it's representation as data-structure.
(type (All [a] (Maybe (List a))))
```

##### type-of
```
## Generates the type corresponding to a given definition or variable.
(let [my-num (: Int 123)]
  (type-of my-num))

## ==
Int
```

##### type:
```
## The type-definition macro.
(type: (List a)
  #Nil
  (#Cons a (List a)))
```

##### undefined
```
## Meant to be used as a stand-in for functions with undefined implementations.
## Undefined expressions will type-check against everything, so they make good dummy implementations.
(def: (square x)
  (-> Int Int)
  (undefined))

## If an undefined expression is ever evaluated, it will raise an error.
```

##### update@
```
## Modifies the value of a record at a given tag, based on some function.
(update@ #age i.inc person)

## Can also work with multiple levels of nesting:
(update@ [#foo #bar #baz] func my-record)

## And, if only the slot/path and (optionally) the value are given, generates a
## mutator function:
(let [updater (update@ [#foo #bar #baz] func)]
  (updater my-record))

(let [updater (update@ [#foo #bar #baz])]
  (updater func my-record))
```

##### with-cursor
```
## Given some text, appends to it a prefix for identifying where the text comes from.
## For example:
(with-cursor (format "User: " user-id))

## Would be the same as:
(format "[the-module,the-line,the-column] " (format "User: " user-id))
```

##### |
```
## Variant types:
(| Text Int Bool)

## The empty tuple, a.k.a. Void.
(|)
```

##### |&gt;
```
## Piping macro.
(|> elems (map ->Text) (interpose " ") (fold Text/append ""))

## =>
(fold Text/append ""
      (interpose " "
                 (map ->Text elems)))
```

##### |&gt;.
```
## Similar to the piping macro, but rather than taking an initial object to work on, creates a function for taking it.
(|> (map ->Text) (interpose " ") (fold Text/append ""))
## =>
(lambda [<something>]
  (fold Text/append ""
         (interpose " "
                    (map ->Text <something>))))
```



### Values
##### .
```
Function composition.
```
`(All [a b c] (-> (-> b c) (-> a b) a c))`

##### (error! message)
```
## Causes an error, with the given error message.
(error! "OH NO!")
```
`(-> Text Bottom)`

##### f.%
```
Frac(tional) remainder.
```
`(-> Frac Frac Frac)`

##### f.*
```
Frac(tional) multiplication.
```
`(-> Frac Frac Frac)`

##### f.+
```
Frac(tional) addition.
```
`(-> Frac Frac Frac)`

##### f.-
```
Frac(tional) substraction.
```
`(-> Frac Frac Frac)`

##### f./
```
Frac(tional) division.
```
`(-> Frac Frac Frac)`

##### f.&lt;
```
Fractional less-than.
```
`(-> Frac Frac Bool)`

##### f.&lt;=
```
Fractional less-than-equal.
```
`(-> Frac Frac Bool)`

##### f.=
```
Fractional equality.
```
`(-> Frac Frac Bool)`

##### f.&gt;
```
Fractional greater-than.
```
`(-> Frac Frac Bool)`

##### f.&gt;=
```
Fractional greater-than-equal.
```
`(-> Frac Frac Bool)`

##### f.max
```
Frac(tional) maximum.
```
`(-> Frac Frac Frac)`

##### f.min
```
Frac(tional) minimum.
```
`(-> Frac Frac Frac)`

##### (frac-to-real input)
`(-> Frac Real)`

##### i.%
```
Int(eger) remainder.
```
`(-> Int Int Int)`

##### i.*
```
Int(eger) multiplication.
```
`(-> Int Int Int)`

##### i.+
```
Int(eger) addition.
```
`(-> Int Int Int)`

##### i.-
```
Int(eger) substraction.
```
`(-> Int Int Int)`

##### i./
```
Int(eger) division.
```
`(-> Int Int Int)`

##### i.&lt;
```
Integer less-than.
```
`(-> Int Int Bool)`

##### i.&lt;=
```
Integer less-than-equal.
```
`(-> Int Int Bool)`

##### i.=
```
Integer equality.
```
`(-> Int Int Bool)`

##### i.&gt;
```
Integer greater-than.
```
`(-> Int Int Bool)`

##### i.&gt;=
```
Integer greater-than-equal.
```
`(-> Int Int Bool)`

##### (i.dec value)
```
Decrement function.
```
`(-> Int Int)`

##### (i.even? n)
`(-> Int Bool)`

##### (i.inc value)
```
Increment function.
```
`(-> Int Int)`

##### i.max
```
Int(eger) maximum.
```
`(-> Int Int Int)`

##### i.min
```
Int(eger) minimum.
```
`(-> Int Int Int)`

##### (i.odd? n)
`(-> Int Bool)`

##### (id x)
```
Identity function.

Does nothing to it's argument and just returns it.
```
`(All [a] (-> a a))`

##### (int-to-nat input)
`(-> Int Nat)`

##### (int-to-real n)
`(-> Int Real)`

##### (is left right)
```
## Tests whether the 2 values are identical (not just "equal").
## This one should succeed:
(let [value 5]
  (is 5 5))

## This one should fail:
(is 5 (i.+ 2 3))
```
`(All [a] (-> a a Bool))`

##### log!
```
Logs message to standard output.

Useful for debugging.
```
`(-> Text Unit)`

##### n.%
```
Nat(ural) remainder.
```
`(-> Nat Nat Nat)`

##### n.*
```
Nat(ural) multiplication.
```
`(-> Nat Nat Nat)`

##### n.+
```
Nat(ural) addition.
```
`(-> Nat Nat Nat)`

##### n.-
```
Nat(ural) substraction.
```
`(-> Nat Nat Nat)`

##### n./
```
Nat(ural) division.
```
`(-> Nat Nat Nat)`

##### n.&lt;
```
Natural less-than.
```
`(-> Nat Nat Bool)`

##### n.&lt;=
```
Natural less-than-equal.
```
`(-> Nat Nat Bool)`

##### n.=
```
Natural equality.
```
`(-> Nat Nat Bool)`

##### n.&gt;
```
Natural greater-than.
```
`(-> Nat Nat Bool)`

##### n.&gt;=
```
Natural greater-than-equal.
```
`(-> Nat Nat Bool)`

##### (n.dec value)
```
Decrement function.
```
`(-> Nat Nat)`

##### (n.even? n)
`(-> Nat Bool)`

##### (n.inc value)
```
Increment function.
```
`(-> Nat Nat)`

##### n.max
```
Nat(ural) maximum.
```
`(-> Nat Nat Nat)`

##### n.min
```
Nat(ural) minimum.
```
`(-> Nat Nat Nat)`

##### (n.odd? n)
`(-> Nat Bool)`

##### (nat-to-int input)
`(-> Nat Int)`

##### not
```
## Boolean negation.

(not true) == false

(not false) == true
```
`(-> Bool Bool)`

##### r.%
```
Real remainder.
```
`(-> Real Real Real)`

##### r.*
```
Real multiplication.
```
`(-> Real Real Real)`

##### r.+
```
Real addition.
```
`(-> Real Real Real)`

##### r.-
```
Real substraction.
```
`(-> Real Real Real)`

##### r./
```
Real division.
```
`(-> Real Real Real)`

##### r.&lt;
```
Real less-than.
```
`(-> Real Real Bool)`

##### r.&lt;=
```
Real less-than-equal.
```
`(-> Real Real Bool)`

##### r.=
```
Real equality.
```
`(-> Real Real Bool)`

##### r.&gt;
```
Real greater-than.
```
`(-> Real Real Bool)`

##### r.&gt;=
```
Real greater-than-equal.
```
`(-> Real Real Bool)`

##### r.max
```
Real minimum.
```
`(-> Real Real Real)`

##### r.min
```
Real minimum.
```
`(-> Real Real Real)`

##### (real-to-frac input)
`(-> Real Frac)`

##### (real-to-int n)
`(-> Real Int)`

# lux/cli

### Types
##### CLI
A command-line interface parser.
```
(type: (CLI a)
  (-> (lux;List lux;Text) (lux/data/error;Error [(lux;List lux;Text) a])))
```

### Macros
##### program:
```
## Defines the entry-point to a program (similar to the "main" function/method in other programming languages).
## Can take a list of all the input parameters to the program, or can destructure them using CLI-option combinators from the lux/cli module.
(program: all-args
  (do Monad<IO>
    [foo init-program
     bar (do-something all-args)]
    (wrap [])))

(program: (name)
  (io (log! (Text/append "Hello, " name))))

(program: ([config config^])
  (do Monad<IO>
    [data (init-program config)]
    (do-something data)))
```

### Structs
##### Applicative&lt;CLI&gt;
`(lux/control/applicative;Applicative CLI)`

##### Functor&lt;CLI&gt;
`(lux/control/functor;Functor CLI)`

##### Monad&lt;CLI&gt;
`(lux/control/monad;Monad CLI)`

### Values
##### (alt optL optR)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (CLI a) (CLI b) (CLI (| a b))))`

##### any
```
Just returns the next input without applying any logic.
```
`(CLI lux;Text)`

##### (assert message test)
```
Fails with the given message if the test is false.
```
`(-> lux;Text lux;Bool (CLI lux;Unit))`

##### (either pl pr)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (CLI a) (CLI a) (CLI a)))`

##### end
```
Ensures there are no more inputs.
```
`(CLI lux;Unit)`

##### (flag names)
```
Checks that a given flag (with multiple possible names) is set.
```
`(-> (lux;List lux;Text) (CLI lux;Bool))`

##### (many opt)
```
1-or-more combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;List a))))`

##### (not opt)
```
The opposite of the given CLI.
```
`(All [a] (-> (CLI a) (CLI lux;Unit)))`

##### (opt opt)
```
Optionality combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;Maybe a))))`

##### (option names)
```
Checks that a given option (with multiple possible names) has a value.
```
`(-> (lux;List lux;Text) (CLI lux;Text))`

##### (parse parser)
```
Parses the next input with a parsing function.
```
`(All [a] (-> (-> lux;Text (lux/data/error;Error a)) (CLI a)))`

##### (run opt inputs)
`(All [a] (-> (CLI a) (lux;List lux;Text) (lux/data/error;Error a)))`

##### (seq optL optR)
```
Sequencing combinator.
```
`(All [a b] (-> (CLI a) (CLI b) (CLI [a b])))`

##### (some opt)
```
0-or-more combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;List a))))`

# lux/codata/cont

### Types
##### Cont
Delimited continuations.
```
(type: (Cont a)
  (All [b] (-> (-> a c) c)))
```

### Macros
##### @lazy
```
## Delays the evaluation of an expression, by wrapping it in a continuation 'thunk'.
(@lazy (some-computation some-input))
```

### Structs
##### Applicative&lt;Cont&gt;
`(lux/control/applicative;Applicative Cont)`

##### Functor&lt;Cont&gt;
`(lux/control/functor;Functor Cont)`

##### Monad&lt;Cont&gt;
`(lux/control/monad;Monad Cont)`

### Values
##### (call/cc f)
```
Call with current continuation.
```
`(All [a b c] (-> (-> (-> a (Cont b c)) (Cont a c)) (Cont a c)))`

##### (run thunk)
```
Forces a continuation thunk to be evaluated.
```
`(All [a] (-> (Cont a) a))`

# lux/codata/env

### Types
##### Env
Computations that have access to some environmental value.
```
(type: (Env r a)
  (-> r a))
```



### Structs
##### Applicative&lt;Env&gt;
`(All [a] (lux/control/applicative;Applicative (Env a)))`

##### (EnvT Monad&lt;M&gt;)
```
Monad transformer for Env.
```
`(All [a] (-> (lux/control/monad;Monad a) (All [b] (lux/control/monad;Monad (All [c] (Env b (a c)))))))`

##### Functor&lt;Env&gt;
`(All [a] (lux/control/functor;Functor (Env a)))`

##### Monad&lt;Env&gt;
`(All [a] (lux/control/monad;Monad (Env a)))`

### Values
##### ask
```
Get the environment.
```
`(All [a] (Env a a))`

##### lift-env
```
Lift monadic values to the Env wrapper.
```
`(All [a b c] (-> (a c) (Env b (a c))))`

##### (local change env-proc)
```
Run computation with a locally-modified environment.
```
`(All [a b] (-> (-> a a) (Env a b) (Env a b)))`

##### (run env env-proc)
`(All [a b] (-> a (Env a b) b))`

# lux/codata/function





### Structs
##### Monoid&lt;Function&gt;
`(lux/control/monoid;Monoid (All [a] (-> a a)))`

### Values
##### (const c)
```
Create constant functions.
```
`(All [a b] (-> a b a))`

##### (flip f)
```
Flips the order of the arguments of a function.
```
`(All [a b c] (-> (-> a b c) b a c))`

# lux/codata/io

> A method for abstracting I/O and effectful computations to make it safe while writing pure functional code.

### Types
##### IO
A type that represents synchronous, effectful computations that may interact with the outside world.
```
(type: (IO a)
  (-> lux;Void a))
```

### Macros
##### io
```
## Delays the evaluation of an expression, by wrapping it in an IO 'thunk'.
## Great for wrapping effectful computations (which won't be performed until the IO is "run").
(io (exec
      (log! msg)
      "Some value..."))
```

### Structs
##### Applicative&lt;IO&gt;
`(lux/control/applicative;Applicative IO)`

##### Functor&lt;IO&gt;
`(lux/control/functor;Functor IO)`

##### Monad&lt;IO&gt;
`(lux/control/monad;Monad IO)`

### Values
##### (run action)
```
A way to execute IO computations and perform their side-effects.
```
`(All [a] (-> (IO a) a))`

# lux/codata/state

### Types
##### State
Stateful computations.
```
(type: (State s a)
  (-> s [s a]))
```

##### State'
Stateful computations decorated by a monad.
```
(type: (State' M s a)
  (-> s (M [s a])))
```



### Structs
##### Applicative&lt;State&gt;
`(All [a] (lux/control/applicative;Applicative (State a)))`

##### Functor&lt;State&gt;
`(All [a] (lux/control/functor;Functor (State a)))`

##### Monad&lt;State&gt;
`(All [a] (lux/control/monad;Monad (State a)))`

##### (StateT Monad&lt;M&gt;)
```
A monad transformer to create composite stateful computations.
```
`(All [a b] (-> (lux/control/monad;Monad a) (lux/control/monad;Monad (State' a b))))`

### Values
##### get
```
Read the current state.
```
`(All [a] (State a a))`

##### (lift-state Monad&lt;M&gt; ma)
```
Lift monadic values to the State' wrapper.
```
`(All [a b c] (-> (lux/control/monad;Monad a) (a c) (State' a b c)))`

##### (local change action)
```
Run computation with a locally-modified state.
```
`(All [a b] (-> (-> a a) (State a b) (State a b)))`

##### (put new-state)
```
Set the new state.
```
`(All [a] (-> a (State a lux;Unit)))`

##### (run state action)
```
Run a stateful computation.
```
`(All [a b] (-> a (State a b) [a b]))`

##### (run' state action)
```
Run a stateful computation decorated by a monad.
```
`(All [a b c] (-> b (State' a b c) (a [b c])))`

##### (update change)
```
Compute the new state.
```
`(All [a] (-> (-> a a) (State a lux;Unit)))`

##### (use user)
```
Run function on current state.
```
`(All [a b] (-> (-> a b) (State a b)))`

# lux/codata/struct/stream

### Types
##### Stream
An infinite stream of lazily-evaluated values.
```
(type: (Stream a)
  (lux/codata/cont;Cont [a (Stream a)]))
```

### Macros
##### ^stream&
```
## Allows destructuring of streams in pattern-matching expressions.
## Caveat emptor: Only use it for destructuring, and not for testing values within the streams.
(let [(^stream& x y z _tail) (some-stream-func 1 2 3)]
  (func x y z))
```

### Structs
##### CoMonad&lt;Stream&gt;
`(lux/control/comonad;CoMonad Stream)`

##### Functor&lt;Stream&gt;
`(lux/control/functor;Functor Stream)`

### Values
##### (at idx s)
`(All [a] (-> lux;Nat (Stream a) a))`

##### (cycle xs)
```
Go over the elements of a list forever.

The list shouldn't be empty.
```
`(All [a] (-> (lux;List a) (lux;Maybe (Stream a))))`

##### (drop pred xs)
`(All [a] (-> lux;Nat (Stream a) (Stream a)))`

##### (drop-while pred xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (Stream a)))`

##### (filter p xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (Stream a)))`

##### (head s)
`(All [a] (-> (Stream a) a))`

##### (iterate f x)
```
Create a stream by applying a function to a value, and to its result, on and on...
```
`(All [a] (-> (-> a a) a (Stream a)))`

##### (partition p xs)
```
Split a stream in two based on a predicate.

The left side contains all entries for which the predicate is true.

The right side contains all entries for which the predicate is false.
```
`(All [a] (-> (-> a lux;Bool) (Stream a) [(Stream a) (Stream a)]))`

##### (repeat x)
```
Repeat a value forever.
```
`(All [a] (-> a (Stream a)))`

##### (split pred xs)
`(All [a] (-> lux;Nat (Stream a) [(lux;List a) (Stream a)]))`

##### (split-while pred xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) [(lux;List a) (Stream a)]))`

##### (tail s)
`(All [a] (-> (Stream a) (Stream a)))`

##### (take pred xs)
`(All [a] (-> lux;Nat (Stream a) (lux;List a)))`

##### (take-while pred xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (lux;List a)))`

##### (unfold step init)
```
A stateful way of infinitely calculating the values of a stream.
```
`(All [a b] (-> (-> a [a b]) a (Stream b)))`

# lux/compiler

> Functions for extracting information from the state of the compiler.



### Macros
##### with-gensyms
```
## Creates new symbols and offers them to the body expression.
(syntax: #export (synchronized lock body)
  (with-gensyms [g!lock g!body g!_]
    (wrap (list (` (let [(~ g!lock) (~ lock)
                         (~ g!_) (lux;_jvm_monitorenter(~ g!lock))
                         (~ g!body) (~ body)
                         (~ g!_) (lux;_jvm_monitorexit(~ g!lock))]
                     (~ g!body)))))))
```

### Structs
##### Applicative&lt;Lux&gt;
`(lux/control/applicative;Applicative lux;Lux)`

##### Functor&lt;Lux&gt;
`(lux/control/functor;Functor lux;Lux)`

##### Monad&lt;Lux&gt;
`(lux/control/monad;Monad lux;Lux)`

### Values
##### (assert message test)
```
Fails with the given message if the test is false.
```
`(-> lux;Text lux;Bool (lux;Lux lux;Unit))`

##### current-module
`(lux;Lux lux;Module)`

##### current-module-name
`(lux;Lux lux;Text)`

##### cursor
```
The cursor of the current expression being analyzed.
```
`(lux;Lux lux;Cursor)`

##### (defs module-name)
```
The entire list of definitions in a module (including the unexported/private ones).
```
`(-> lux;Text (lux;Lux (lux;List [lux;Text lux;Def])))`

##### (either left right)
```
Pick whichever computation succeeds.
```
`(All [a] (-> (lux;Lux a) (lux;Lux a) (lux;Lux a)))`

##### expected-type
```
The expected type of the current expression being analyzed.
```
`(lux;Lux lux;Type)`

##### export?
```
Checks whether a definition is exported.
```
`(-> lux;Anns lux;Bool)`

##### (exports module-name)
```
All the exported definitions in a module.
```
`(-> lux;Text (lux;Lux (lux;List [lux;Text lux;Def])))`

##### (fail msg)
```
Fails with the given message.
```
`(All [a] (-> lux;Text (lux;Lux a)))`

##### (find-def name)
```
Looks-up a definition's whole data in the available modules (including the current one).
```
`(-> lux;Ident (lux;Lux lux;Def))`

##### (find-def-type name)
```
Looks-up a definition's type in the available modules (including the current one).
```
`(-> lux;Ident (lux;Lux lux;Type))`

##### (find-macro ident)
`(-> lux;Ident (lux;Lux (lux;Maybe lux;Macro)))`

##### (find-module name)
`(-> lux;Text (lux;Lux lux;Module))`

##### (find-type name)
```
Looks-up the type of either a local variable or a definition.
```
`(-> lux;Ident (lux;Lux lux;Type))`

##### (find-type-def name)
```
Finds the value of a type definition (such as Int, Top or Compiler).
```
`(-> lux;Ident (lux;Lux lux;Type))`

##### (find-var-type name)
```
Looks-up the type of a local variable somewhere in the environment.
```
`(-> lux;Text (lux;Lux lux;Type))`

##### (flag-set? flag-name anns)
```
Finds out whether an annotation-as-a-flag is set (has value 'true').
```
`(-> lux;Ident lux;Anns lux;Bool)`

##### (func-args anns)
```
Looks up the arguments of a function.
```
`(-> lux;Anns (lux;List lux;Text))`

##### (gensym prefix)
```
Generates a unique identifier as an AST node (ready to be used in code templates).

A prefix can be given (or just be empty text "") to better identify the code for debugging purposes.
```
`(-> lux;Text (lux;Lux lux;AST))`

##### (get-ann tag anns)
```
Looks-up a particular annotation's value within the set of annotations.
```
`(-> lux;Ident lux;Anns (lux;Maybe lux;Ann-Value))`

##### (get-bool-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Bool))`

##### (get-char-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Char))`

##### get-compiler
```
Obtains the current state of the compiler.
```
`(lux;Lux lux;Compiler)`

##### (get-dict-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe (lux;List [lux;Text lux;Ann-Value])))`

##### (get-doc anns)
```
Looks-up a definition's documentation.
```
`(-> lux;Anns (lux;Maybe lux;Text))`

##### (get-ident-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Ident))`

##### (get-int-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Int))`

##### (get-list-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe (lux;List lux;Ann-Value)))`

##### (get-real-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Real))`

##### (get-text-ann tag anns)
`(-> lux;Ident lux;Anns (lux;Maybe lux;Text))`

##### hidden?
```
Checks whether a definition is hidden.
```
`(-> lux;Anns lux;Bool)`

##### (imported-modules module-name)
```
All the modules imported by a specified module.
```
`(-> lux;Text (lux;Lux (lux;List lux;Text)))`

##### locals
```
All the local variables currently in scope, separated in different scopes.
```
`(lux;Lux (lux;List (lux;List [lux;Text lux;Type])))`

##### (macro-expand syntax)
```
Given code that requires applying a macro, expands repeatedly until no more direct macro-calls are left.

Otherwise, returns the code as-is.
```
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

##### (macro-expand-1 token)
```
Works just like macro-expand, except that it ensures that the output is a single AST token.
```
`(-> lux;AST (lux;Lux lux;AST))`

##### (macro-expand-all syntax)
```
Expands all macro-calls everywhere recursively, until only primitive/base code remains.
```
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

##### (macro-expand-once syntax)
```
Given code that requires applying a macro, does it once and returns the result.

Otherwise, returns the code as-is.
```
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

##### macro?
```
Checks whether a definition is a macro.
```
`(-> lux;Anns lux;Bool)`

##### (module-exists? module)
`(-> lux;Text (lux;Lux lux;Bool))`

##### modules
```
All the available modules (including the current one).
```
`(lux;Lux (lux;List [lux;Text lux;Module]))`

##### (normalize ident)
```
If given an identifier without a module prefix, gives it the current module's name as prefix.

Otherwise, returns the identifier as-is.
```
`(-> lux;Ident (lux;Lux lux;Ident))`

##### (resolve-tag tag)
```
Given a tag, finds out what is its index, its related tag-list and it's associated type.
```
`(-> lux;Ident (lux;Lux [lux;Nat (lux;List lux;Ident) lux;Type]))`

##### (run compiler action)
`(All [a] (-> lux;Compiler (lux;Lux a) (lux/data/error;Error a)))`

##### (run' compiler action)
`(All [a] (-> lux;Compiler (lux;Lux a) (lux/data/error;Error [lux;Compiler a])))`

##### sig?
```
Checks whether a definition is a signature.
```
`(-> lux;Anns lux;Bool)`

##### struct?
```
Checks whether a definition is a structure.
```
`(-> lux;Anns lux;Bool)`

##### (tag-lists module)
```
All the tag-lists defined in a module, with their associated types.
```
`(-> lux;Text (lux;Lux (lux;List [(lux;List lux;Ident) lux;Type])))`

##### (tags-of type-name)
```
All the tags associated with a type definition.
```
`(-> lux;Ident (lux;Lux (lux;List lux;Ident)))`

##### (type-args anns)
```
Looks up the arguments of a parameterized type.
```
`(-> lux;Anns (lux;List lux;Text))`

##### type-rec?
```
Checks whether a definition is a recursive type.
```
`(-> lux;Anns lux;Bool)`

##### type?
```
Checks whether a definition is a type.
```
`(-> lux;Anns lux;Bool)`

##### (un-alias def-name)
```
Given an aliased definition's name, returns the original definition being referenced.
```
`(-> lux;Ident (lux;Lux lux;Ident))`

# lux/concurrency/actor

> The actor model of concurrency.

### Types
##### Actor
An actor, defined as all the necessities it requires.
```
(type: (Actor s m)
  {# mailbox (lux/concurrency/stm;Var m)
   # kill-signal (lux/concurrency/promise;Promise lux;Unit)
   # obituary (lux/concurrency/promise;Promise [(lux;Maybe lux;Text) s (lux;List m)])})
```

##### Behavior
An actor's behavior when messages are received.
```
(type: (Behavior s m)
  {# step (-> (Actor s m) m s (lux/concurrency/promise;Promise (lux/data/error;Error s)))
   # end (-> (lux;Maybe lux;Text) s (lux/concurrency/promise;Promise lux;Unit))})
```

### Macros
##### actor:
```
## Allows defining an actor, with a pice of state and a set of methods that can be called on it.
## A method can access the actor's state through the *state* variable.
## A method can also access the actor itself through the *self* variable.
## A method may succeed or fail (in case of failure, the actor dies). This is handled through the Either type.
## A method's output must be a promise containing a 2-tuple with the updated state and a return value.
## All methods are run implicitly within the Promise monad.
(actor: #export Adder
  Int

  (method: (count! [to-add Int])
    [Int Int]
    (if (i.>= 0 to-add)
      (let [new-state (i.+ to-add *state*)]
        (wrap (#lux;Right[new-state [*state* new-state]])))
      (wrap (#lux;Left"Can't add negative numbers!")))))
```



### Values
##### (alive? actor)
`(All [a b] (-> (Actor a b) lux;Bool))`

##### (keep-alive init behavior)
```
Given initial-state and a behavior, spawns an actor that will reboot if it dies of errors.

However, if it is killed, it won't re-spawn.
```
`(All [a b] (-> a (Behavior a b) (lux/codata/io;IO (Actor a b))))`

##### poison
```
Immediately kills the given actor (if it's not already dead).
```
`(All [a b] (-> (Actor a b) (lux/codata/io;IO lux;Bool)))`

##### (send message actor)
```
Communicate with an actor through message passing.
```
`(All [a b] (-> b (Actor a b) (lux/concurrency/promise;Promise lux;Bool)))`

##### (spawn init behavior)
```
Given a behavior and initial state, spawns an actor and returns it.
```
`(All [a b] (-> a (Behavior a b) (lux/codata/io;IO (Actor a b))))`

# lux/concurrency/atom

### Types
##### Atom
Atomic references that are safe to mutate concurrently.
```
(type: (Atom a)
  ((All [b] (host java.util.concurrent.atomic.AtomicReference c)) a))
```





### Values
##### (atom value)
`(All [a] (-> a (Atom a)))`

##### (compare-and-swap current new atom)
```
Only mutates an atom if you can present it's current value.

That guarantees that atom wasn't updated since you last read from it.
```
`(All [a] (-> a a (Atom a) (lux/codata/io;IO lux;Bool)))`

##### (get atom)
`(All [a] (-> (Atom a) (lux/codata/io;IO a)))`

##### (set value atom)
`(All [a] (-> a (Atom a) (lux/codata/io;IO lux;Unit)))`

##### (update f atom)
```
Updates an atom by applying a function to its current value.

If it fails to update it (because some other process wrote to it first), it will retry until it succeeds.

The retries will be done with the new values of the atom, as they show up.
```
`(All [a] (-> (-> a a) (Atom a) (lux/codata/io;IO lux;Unit)))`

# lux/concurrency/frp

### Types
##### Chan
An asynchronous channel of values which may be closed.

Reading from a channel does not remove the read piece of data, as it can still be accessed if you have an earlier node of the channel.
```
(type: (Chan a)
  (lux/concurrency/promise;Promise (lux;Maybe [a (Chan a)])))
```

### Macros
##### chan
```
## Makes an uninitialized Chan (in this case, of Unit).
(chan Unit)

## The type is optional.
(chan)
```

### Structs
##### Applicative&lt;Chan&gt;
`(lux/control/applicative;Applicative Chan)`

##### Functor&lt;Chan&gt;
`(lux/control/functor;Functor Chan)`

##### Monad&lt;Chan&gt;
`(lux/control/monad;Monad Chan)`

### Values
##### (as-chan p)
`(All [a] (-> (lux/concurrency/promise;Promise a) (Chan a)))`

##### (close chan)
`(All [a] (-> (Chan a) (lux/codata/io;IO lux;Bool)))`

##### (consume xs)
```
Reads the entirety of a channel's contents and returns them as a list.
```
`(All [a] (-> (Chan a) (lux/concurrency/promise;Promise (lux;List a))))`

##### (filter p xs)
`(All [a] (-> (-> a lux;Bool) (Chan a) (Chan a)))`

##### (fold f init xs)
```
Asynchronous fold over channels.
```
`(All [a b] (-> (-> b a (lux/concurrency/promise;Promise a)) a (Chan b) (lux/concurrency/promise;Promise a)))`

##### (merge xss)
```
Fuse all the elements in a list of channels by piping them onto a new output channel.
```
`(All [a] (-> (lux;List (Chan a)) (Chan a)))`

##### (no-dups eq xs)
```
Multiple consecutive equal values in the input channel will just be single value in the output channel.
```
`(All [a] (-> (lux/control/eq;Eq a) (Chan a) (Chan a)))`

##### (pipe input output)
```
Copy/pipe the contents of a channel on to another.
```
`(All [a] (-> (Chan a) (Chan a) (lux/concurrency/promise;Promise lux;Unit)))`

##### (write value chan)
```
Write to a channel, so long as it's still open.
```
`(All [a] (-> a (Chan a) (lux/codata/io;IO (lux;Maybe (Chan a)))))`

# lux/concurrency/promise

### Types
##### Promise
Represents values produced by asynchronous computations (unlike IO, which is synchronous).
```
(type: (Promise a)
  (lux/concurrency/atom;Atom (Promise-State a)))
```

### Macros
##### promise
```
## Makes an uninitialized Promise (in this example, of Unit).
(promise Unit)

## The type is optional.
(promise)
```

### Structs
##### Applicative&lt;Promise&gt;
`(lux/control/applicative;Applicative Promise)`

##### Functor&lt;Promise&gt;
`(lux/control/functor;Functor Promise)`

##### Monad&lt;Promise&gt;
`(lux/control/monad;Monad Promise)`

### Values
##### (alt left right)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Promise a) (Promise b) (Promise (| a b))))`

##### concurrency-level
`lux;Nat`

##### (delay time value)
```
Delivers a value after a certain period has passed.
```
`(All [a] (-> lux;Nat a (Promise a)))`

##### (either left right)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Promise a) (Promise a) (Promise a)))`

##### (future computation)
```
Runs an I/O computation on its own process and returns an Promise that will eventually host its result.
```
`(All [a] (-> (lux/codata/io;IO a) (Promise a)))`

##### (poll promise)
```
Checks whether an Promise's value has already been resolved.
```
`(All [a] (-> (Promise a) (lux;Maybe a)))`

##### (resolve value promise)
```
Sets an Promise's value if it hasn't been done yet.
```
`(All [a] (-> a (Promise a) (lux/codata/io;IO lux;Bool)))`

##### (seq left right)
```
Sequencing combinator.
```
`(All [a b] (-> (Promise a) (Promise b) (Promise [a b])))`

##### (time-out time promise)
```
Wait for a Promise to be resolved within the specified amount of milliseconds.
```
`(All [a] (-> lux;Nat (Promise a) (Promise (lux;Maybe a))))`

##### (wait time)
```
Returns a Promise that will be resolved after the specified amount of milliseconds.
```
`(-> lux;Nat (Promise lux;Unit))`

# lux/concurrency/stm

### Types
##### STM
A computation which updates a transaction and produces a value.
```
(type: (STM a)
  (-> Tx [Tx a]))
```

##### Var
A mutable cell containing a value, and observers that will be alerted of any change to it.
```
(type: (Var a)
  (lux/concurrency/atom;Atom (Var-State a)))
```



### Structs
##### Applicative&lt;STM&gt;
`(lux/control/applicative;Applicative STM)`

##### Functor&lt;STM&gt;
`(lux/control/functor;Functor STM)`

##### Monad&lt;STM&gt;
`(lux/control/monad;Monad STM)`

### Values
##### (commit stm-proc)
```
Commits a transaction and returns its result (asynchronously).

Note that a transaction may be re-run an indeterminate number of times if other transactions involving the same variables successfully commit first.

For this reason, it's important to note that transactions must be free from side-effects, such as I/O.
```
`(All [a] (-> (STM a) (lux/concurrency/promise;Promise a)))`

##### (follow label target)
```
Creates a channel (identified by a label) that will receive all changes to the value of the given var.
```
`(All [a] (-> lux;Text (Var a) (lux/codata/io;IO (lux/concurrency/frp;Chan a))))`

##### (read var)
`(All [a] (-> (Var a) (STM a)))`

##### (read! var)
```
Reads var immediately, without going through a transaction.
```
`(All [a] (-> (Var a) (lux/codata/io;IO a)))`

##### (unfollow label target)
```
Stop tracking the changes to a Var.

Caveat emptor: It won't close any Chan that used to track the changes.
```
`(All [a] (-> lux;Text (Var a) (lux/codata/io;IO lux;Unit)))`

##### (update f var)
```
Will update a Var's value, and return a tuple with the old and the new values.
```
`(All [a] (-> (-> a a) (Var a) (STM [a a])))`

##### (update! f var)
```
Will update a Var's value, and return a tuple with the old and the new values.
```
`(All [a] (-> (-> a a) (Var a) (lux/codata/io;IO [a a])))`

##### (var value)
```
Creates a new STM var, with a default value.
```
`(All [a] (-> a (Var a)))`

##### (write value var)
`(All [a] (-> a (Var a) (STM lux;Unit)))`

##### (write! new-value var)
```
Writes value to var immediately, without going through a transaction.
```
`(All [a] (-> a (Var a) (lux/codata/io;IO lux;Unit)))`

# lux/control/applicative

### Types
##### Applicative
Applicative functors.
```
(sig: (Applicative f)
  (: (lux/control/functor;Functor f)
     functor)
   (: (All [b] (-> b (f b)))
     wrap)
   (: (All [b c] (-> (f (-> b c)) (f b) (f c)))
     apply))
```



### Structs
##### (compA Applicative&lt;F&gt; Applicative&lt;G&gt;)
```
Applicative functor composition.
```
`(All [a b] (-> (Applicative a) (Applicative b) (Applicative (All [c] (a (b c))))))`



# lux/control/bounded

### Types
##### Bounded
A representation of top and bottom boundaries for an ordered type.
```
(sig: (Bounded a)
  (: a
     top)
   (: a
     bottom))
```







# lux/control/codec

### Types
##### Codec
A way to move back-and-forth between a type and an alternative representation for it.
```
(sig: (Codec m a)
  (: (-> a m)
     encode)
   (: (-> m (lux/data/error;Error a))
     decode))
```



### Structs
##### (compC Codec&lt;c,b&gt; Codec&lt;b,a&gt;)
```
Codec composition.
```
`(All [a b c] (-> (Codec c b) (Codec b a) (Codec c a)))`



# lux/control/comonad

### Types
##### CoMonad
CoMonads are the opposite/complement to monads.

CoMonadic structures are often infinite in size and built upon lazily-evaluated functions.
```
(sig: (CoMonad w)
  (: (lux/control/functor;Functor w)
     functor)
   (: (All [b] (-> (w b) b))
     unwrap)
   (: (All [b] (-> (w b) (w (w b))))
     split))
```

### Macros
##### be
```
## A co-monadic parallel to the "do" macro.
(let [square (lambda [n] (i.* n n))]
  (be CoMonad<Stream>
    [inputs (iterate i.inc 2)]
    (square (head inputs))))
```





# lux/control/effect

> Algebraic effects.

### Types
##### Eff
A Free Monad implementation for algebraic effects.
```
(type: (Eff F a)
  (# Pure a)
  (# Effect (F (Eff F a))))
```

##### Handler
A way to interpret effects into arbitrary monads.
```
(sig: (Handler E M)
  (: (lux/control/monad;Monad M)
     monad)
   (: (All [c] (-> (E c) (M c)))
     handle))
```

### Macros
##### doE
```
## An alternative to the 'do' macro for monads.
(with-handler Handler<EffABC,IO>
  (doE Functor<EffABC>
    [a (lift fieldA)
     b (lift fieldB)
     c (lift fieldC)]
    (wrap ($_ n.+ a b c))))
```

##### effect:
```
## Define effects by specifying which operations and constants a handler must provide.
(effect: #export EffA
  (opA [Nat Text] Bool)
  (fieldA Nat))

## In this case, 'opA' will be a function (-> Nat Text Bool).
## 'fieldA' will be a value provided by a handler.
```

##### handler:
```
## Define effect handlers by implementing the operations and values of an effect.
(handler: _
  (=> EffA [IO Monad<IO>])
  (def: (opA length sample)
    (:: Monad<IO> wrap (n.< length
                            (size sample))))

  (def: fieldA (:: Monad<IO> wrap +10)))

## Since a name for the handler was not specified, 'handler:' will generate the name as Handler<EffA,IO>.
```

##### lift
```
## A way to (automatically) lift effectful fields and operations from simple effects into the larger space of composite effects.
(with-handler Handler<EffABC,IO>
  (doE Functor<EffABC>
    [a (lift fieldA)
     b (lift fieldB)
     c (lift fieldC)]
    (wrap ($_ n.+ a b c))))
```

##### |E
```
## A way to combine smaller effect into a larger effect.
(type: EffABC (|E EffA EffB EffC))
```

##### |F
```
## A way to combine smaller effect functors into a larger functor.
(def: Functor<EffABC>
  (Functor EffABC)
  (|F Functor<EffA> Functor<EffB> Functor<EffC>))
```

##### |H
```
## A way to combine smaller effect handlers into a larger handler.
(def: Handler<EffABC,IO>
  (Handler EffABC lux/codata/io;IO)
  (|H lux/codata/io;Monad<IO>
      Handler<EffA,IO> Handler<EffB,IO> Handler<EffC,IO>))
```

### Structs
##### (Applicative&lt;Eff&gt; dsl)
`(All [a] (-> (lux/control/functor;Functor a) (lux/control/applicative;Applicative (Eff a))))`

##### (Functor&lt;Eff&gt; dsl)
`(All [a] (-> (lux/control/functor;Functor a) (lux/control/functor;Functor (Eff a))))`

##### (Monad&lt;Eff&gt; dsl)
`(All [a] (-> (lux/control/functor;Functor a) (lux/control/monad;Monad (Eff a))))`

### Values
##### (with-handler handler body)
```
Handles an effectful computation with the given handler to produce a monadic value.
```
`(All [a b c] (-> (Handler a b) (Eff a c) (b c)))`

# lux/control/enum

### Types
##### Enum
Enumerable types, with a notion of moving forward and backwards through a type's instances.
```
(sig: (Enum e)
  (: (lux/control/ord;Ord e)
     ord)
   (: (-> e e)
     succ)
   (: (-> e e)
     pred))
```





### Values
##### (range (^open) from to)
```
An inclusive [from, to] range of values.
```
`(All [a] (-> (Enum a) a a (lux;List a)))`

# lux/control/eq

### Types
##### Eq
Equality for a type's instances.
```
(sig: (Eq a)
  (: (-> a a lux;Bool)
     =))
```





### Values
##### (conj left right)
`(All [a b] (-> (Eq a) (Eq b) (Eq [a b])))`

##### (disj left right)
`(All [a b] (-> (Eq a) (Eq b) (Eq (| a b))))`

# lux/control/fold

### Types
##### Fold
Iterate over a structure's values to build a summary value.
```
(sig: (Fold F)
  (: (All [b c] (-> (-> c b b) b (F c) b))
     fold))
```







# lux/control/functor

### Types
##### Functor
```
(sig: (Functor f)
  (: (All [b c] (-> (-> b c) (f b) (f c)))
     map))
```



### Structs
##### (compF Functor&lt;F&gt; Functor&lt;G&gt;)
```
Functor composition.
```
`(All [a b] (-> (Functor a) (Functor b) (Functor (All [c] (a (b c))))))`



# lux/control/hash

### Types
##### Hash
A way to produce hash-codes for a type's instances.

A necessity when working with some data-structures, such as dictionaries or sets.
```
(sig: (Hash a)
  (: (lux/control/eq;Eq a)
     eq)
   (: (-> a lux;Nat)
     hash))
```







# lux/control/monad

### Types
##### Monad
```
(sig: (Monad m)
  (: (lux/control/applicative;Applicative m)
     applicative)
   (: (All [b] (-> (m (m b)) (m b)))
     join))
```

### Macros
##### do
```
## Macro for easy concatenation of monadic operations.
(do Monad<Maybe>
  [y (f1 x)
   z (f2 z)]
  (wrap (f3 z)))
```



### Values
##### (foldM monad f init xs)
```
Fold a list with a monad-producing function.
```
`(All [a b c] (-> (Monad a) (-> c b (a b)) b (lux;List c) (a b)))`

##### (liftM Monad&lt;M&gt; f)
```
Lift a normal function into the space of monads.
```
`(All [a b c] (-> (Monad a) (-> b c) (a b) (a c)))`

##### (mapM monad f xs)
```
Apply a monad-producing function to all values in a list.
```
`(All [a b c] (-> (Monad a) (-> b (a c)) (lux;List b) (a (lux;List c))))`

##### (seqM monad xs)
```
Run all the monadic values in the list and produce a list of the base values.
```
`(All [a b] (-> (Monad a) (lux;List (a b)) (a (lux;List b))))`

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







# lux/control/ord

### Types
##### Ord
A signature for types that possess some sense of ordering among their elements.
```
(sig: (Ord a)
  (: (lux/control/eq;Eq a)
     eq)
   (: (-> a a lux;Bool)
     <)
   (: (-> a a lux;Bool)
     <=)
   (: (-> a a lux;Bool)
     >)
   (: (-> a a lux;Bool)
     >=))
```





### Values
##### (max ord x y)
`(All [a] (-> (Ord a) a a a))`

##### (min ord x y)
`(All [a] (-> (Ord a) a a a))`

##### (ord eq &lt;)
`(All [a] (-> (lux/control/eq;Eq a) (-> a a lux;Bool) (Ord a)))`

# lux/data/bit







### Values
##### (& param subject)
```
Bitwise and.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (&lt;&lt; param subject)
```
Bitwise shift-left.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (&gt;&gt; param subject)
```
Bitwise shift-right.
```
`(-> lux;Nat lux;Int lux;Int)`

##### (&gt;&gt;&gt; param subject)
```
Bitwise unsigned-shift-right.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (^ param subject)
```
Bitwise xor.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (clear idx input)
```
Clear bit at given index.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (count subject)
```
Count the number of 1s in a bit-map.
```
`(-> lux;Nat lux;Nat)`

##### (flip idx input)
```
Flip bit at given index.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (rotate-left distance input)
`(-> lux;Nat lux;Nat lux;Nat)`

##### (rotate-right distance input)
`(-> lux;Nat lux;Nat lux;Nat)`

##### (set idx input)
```
Set bit at given index.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### (set? idx input)
`(-> lux;Nat lux;Nat lux;Bool)`

##### (| param subject)
```
Bitwise or.
```
`(-> lux;Nat lux;Nat lux;Nat)`

##### ~
```
Bitwise negation.
```
`(-> lux;Nat lux;Nat)`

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

# lux/data/char





### Structs
##### Codec&lt;Text,Char&gt;
`(lux/control/codec;Codec lux;Text lux;Char)`

##### Eq&lt;Char&gt;
`(lux/control/eq;Eq lux;Char)`

##### Hash&lt;Char&gt;
`(lux/control/hash;Hash lux;Char)`

##### Ord&lt;Char&gt;
`(lux/control/ord;Ord lux;Char)`

### Values
##### (as-text x)
`(-> lux;Char lux;Text)`

##### (char x)
`(-> lux;Nat lux;Char)`

##### (code x)
`(-> lux;Char lux;Nat)`

##### (space? x)
```
Checks whether the character is white-space.
```
`(-> lux;Char lux;Bool)`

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

# lux/data/error/exception

> Exception-handling functionality built on top of the Error type.

### Types
##### Exception
An exception provides a way to decorate error messages.
```
(type: Exception
  (-> lux;Text lux;Text))
```

### Macros
##### exception:
```
## Define a new exception type.
## It moslty just serves as a way to tag error messages for later catching.
(exception: #export Some-Exception)
```



### Values
##### (catch exception then try)
```
If a particular exception is detected on a possibly-erroneous value, handle it.

If no exception was detected, or a different one from the one being checked, then pass along the original value.
```
`(All [a] (-> Exception (-> lux;Text a) (lux/data/error;Error a) (lux/data/error;Error a)))`

##### (otherwise to-do try)
```
If no handler could be found to catch the exception, then run a function as a last-resort measure.
```
`(All [a] (-> (-> lux;Text a) (lux/data/error;Error a) a))`

##### (return value)
```
A way to lift normal values into the error-handling context.
```
`(All [a] (-> a (lux/data/error;Error a)))`

##### (throw exception message)
```
Decorate an error message with an Exception and lift it into the error-handling context.
```
`(All [a] (-> Exception lux;Text (lux/data/error;Error a)))`

# lux/data/format/json

> Functionality for reading, generating and processing values in the JSON format.
> 
> For more information, please see: http://www.json.org/

### Types
##### Array
```
(type: Array
  (lux/data/struct/vector;Vector JSON))
```

##### Boolean
```
(type: Boolean
  lux;Bool)
```

##### Gen
JSON generators.
```
(type: (Gen a)
  (-> a JSON))
```

##### JSON
```
(type: #rec JSON
  (# Null Null)
  (# Boolean Boolean)
  (# Number Number)
  (# String String)
  (# Array (lux/data/struct/vector;Vector JSON))
  (# Object (lux/data/struct/dict;Dict String JSON)))
```

##### Null
```
(type: Null
  lux;Unit)
```

##### Number
```
(type: Number
  lux;Real)
```

##### Object
```
(type: Object
  (lux/data/struct/dict;Dict String JSON))
```

##### Parser
JSON parsers.
```
(type: (Parser a)
  (-> JSON (lux/data/error;Error a)))
```

##### String
```
(type: String
  lux;Text)
```

### Macros
##### Codec&lt;JSON,?&gt;
```
## A macro for automatically producing JSON codecs.
(type: Variant
  (#Case0 Bool)
  (#Case1 Int)
  (#Case2 Real))

(type: Record
  {#unit Unit
   #bool Bool
   #int Int
   #real Real
   #char Char
   #text Text
   #maybe (Maybe Int)
   #list (List Int)
   #variant Variant
   #tuple [Int Real Char]})

(derived: (Codec<JSON,?> Record))
```

##### json
```
## A way to produce JSON literals.
(json true)

(json 123)

(json 456.78)

(json "Some text")

(json #null)

(json ["this" "is" "an" "array"])

(json {"this" "is"
       "an" "object"})
```

##### shape
```
## Builds a parser that ensures the (inclusive) shape of an array or object.
(shape [bool! int! real!])

(shape {"isAlive" bool!
        "age" int!
        "income" real!})
```

##### shape!
```
## Builds a parser that ensures the (exclusive) shape of an array or object.
(shape! [bool! int! real!])

(shape! {"isAlive" bool!
         "age" int!
         "income" real!})
```

### Structs
##### Applicative&lt;Parser&gt;
`(lux/control/applicative;Applicative Parser)`

##### Codec&lt;Text,JSON&gt;
`(lux/control/codec;Codec lux;Text JSON)`

##### Eq&lt;JSON&gt;
`(lux/control/eq;Eq JSON)`

##### Functor&lt;Parser&gt;
`(lux/control/functor;Functor Parser)`

##### Monad&lt;Parser&gt;
`(lux/control/monad;Monad Parser)`

### Values
##### (alt pa pb json)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Parser a) (Parser b) (Parser (| a b))))`

##### any
```
Just returns the JSON input without applying any logic.
```
`(Parser JSON)`

##### (array parser)
```
Parses a JSON array, assuming that every element can be parsed the same way.
```
`(All [a] (-> (Parser a) (Parser (lux;List a))))`

##### (array-size! size json)
```
Ensures a JSON array has the specified size.
```
`(-> lux;Nat (Parser lux;Unit))`

##### (at idx parser)
```
Parses an element inside a JSON array.
```
`(All [a] (-> lux;Nat (Parser a) (Parser a)))`

##### (bool json)
```
Reads a JSON value as bool.
```
`(Parser lux;Bool)`

##### (bool! test json)
```
Ensures a JSON value is a boolean.
```
`(-> lux;Bool (Parser lux;Unit))`

##### (bool? test json)
```
Asks whether a JSON value is a boolean.
```
`(-> lux;Bool (Parser lux;Bool))`

##### (char json)
```
Reads a JSON value as a single-character string.
```
`(Parser lux;Char)`

##### (char! test json)
```
Ensures a JSON value is a single-character string with the specified character.
```
`(-> lux;Char (Parser lux;Unit))`

##### (char? test json)
```
Asks whether a JSON value is a single-character string with the specified character.
```
`(-> lux;Char (Parser lux;Bool))`

##### (either pl pr json)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Parser a) (Parser a) (Parser a)))`

##### (ensure test parser json)
```
Only parses a JSON if it passes a test (which is also a parser).
```
`(All [a] (-> (Parser lux;Unit) (Parser a) (Parser a)))`

##### (field field-name parser)
```
Parses a field inside a JSON object.
```
`(All [a] (-> lux;Text (Parser a) (Parser a)))`

##### (fields json)
```
Get all the fields in a JSON object.
```
`(-> JSON (lux/data/error;Error (lux;List String)))`

##### (gen-array value)
```
A JSON generator for arrays.
```
`(Gen Array)`

##### (gen-boolean value)
```
A JSON generator for booleans.
```
`(Gen Boolean)`

##### (gen-nullable gen)
```
Builds a JSON generator for potentially inexistent values.
```
`(All [a] (-> (Gen a) (Gen (lux;Maybe a))))`

##### (gen-number value)
```
A JSON generator for numbers.
```
`(Gen Number)`

##### (gen-object value)
```
A JSON generator for objects.
```
`(Gen Object)`

##### (gen-string value)
```
A JSON generator for strings.
```
`(Gen String)`

##### (get key json)
```
A JSON object field getter.
```
`(-> String JSON (lux/data/error;Error JSON))`

##### (get-array key json)
```
A JSON object field getter for arrays.
```
`(-> lux;Text JSON (lux/data/error;Error Array))`

##### (get-boolean key json)
```
A JSON object field getter for booleans.
```
`(-> lux;Text JSON (lux/data/error;Error Boolean))`

##### (get-number key json)
```
A JSON object field getter for numbers.
```
`(-> lux;Text JSON (lux/data/error;Error Number))`

##### (get-object key json)
```
A JSON object field getter for objects.
```
`(-> lux;Text JSON (lux/data/error;Error Object))`

##### (get-string key json)
```
A JSON object field getter for strings.
```
`(-> lux;Text JSON (lux/data/error;Error String))`

##### (int json)
```
Reads a JSON value as int.
```
`(Parser lux;Int)`

##### (int! test json)
```
Ensures a JSON value is a number.
```
`(-> lux;Int (Parser lux;Unit))`

##### (int? test json)
```
Asks whether a JSON value is a number.
```
`(-> lux;Int (Parser lux;Bool))`

##### null
```
The null JSON value.
```
`JSON`

##### (nullable parser)
```
A parser that can handle the presence of null values.
```
`(All [a] (-> (Parser a) (Parser (lux;Maybe a))))`

##### (object parser)
```
Parses a JSON object, assuming that every field's value can be parsed the same way.
```
`(All [a] (-> (Parser a) (Parser (lux/data/struct/dict;Dict String a))))`

##### (object-fields! wanted-fields json)
```
Ensures that every field in the list of wanted-fields is present in a JSON object.
```
`(-> (lux;List String) (Parser lux;Unit))`

##### (opt p json)
```
Optionality combinator.
```
`(All [a] (-> (Parser a) (Parser (lux;Maybe a))))`

##### (real json)
```
Reads a JSON value as real.
```
`(Parser lux;Real)`

##### (real! test json)
```
Ensures a JSON value is a number.
```
`(-> lux;Real (Parser lux;Unit))`

##### (real? test json)
```
Asks whether a JSON value is a number.
```
`(-> lux;Real (Parser lux;Bool))`

##### (run parser json)
`(All [a] (-> (Parser a) JSON (lux/data/error;Error a)))`

##### (seq pa pb)
```
Sequencing combinator.
```
`(All [a b] (-> (Parser a) (Parser b) (Parser [a b])))`

##### (set key value json)
```
A JSON object field setter.
```
`(-> String JSON JSON (lux/data/error;Error JSON))`

##### (text json)
```
Reads a JSON value as text.
```
`(Parser lux;Text)`

##### (text! test json)
```
Ensures a JSON value is a string.
```
`(-> lux;Text (Parser lux;Unit))`

##### (text? test json)
```
Asks whether a JSON value is a string.
```
`(-> lux;Text (Parser lux;Bool))`

##### (unit json)
```
Reads a JSON value as unit.
```
`(Parser lux;Unit)`

# lux/data/ident





### Structs
##### Codec&lt;Text,Ident&gt;
`(lux/control/codec;Codec lux;Text lux;Ident)`

##### Eq&lt;Ident&gt;
`(lux/control/eq;Eq lux;Ident)`

##### Hash&lt;Ident&gt;
`(lux/control/hash;Hash lux;Ident)`

### Values
##### (module [module name])
`(-> lux;Ident lux;Text)`

##### (name [module name])
`(-> lux;Ident lux;Text)`

# lux/data/identity

### Types
##### Identity
```
(type: (Identity a)
  a)
```



### Structs
##### Applicative&lt;Identity&gt;
`(lux/control/applicative;Applicative Identity)`

##### CoMonad&lt;Identity&gt;
`(lux/control/comonad;CoMonad Identity)`

##### Functor&lt;Identity&gt;
`(lux/control/functor;Functor Identity)`

##### Monad&lt;Identity&gt;
`(lux/control/monad;Monad Identity)`



# lux/data/log

### Types
##### Log
Represents a value with an associated 'log' value to record arbitrary information.
```
(type: (Log l a)
  {# log l
   # value a})
```



### Structs
##### (Applicative&lt;Log&gt; mon)
`(All [a] (-> (lux/control/monoid;Monoid a) (lux/control/applicative;Applicative (Log a))))`

##### Functor&lt;Log&gt;
`(All [a] (lux/control/functor;Functor (Log a)))`

##### (LogT Monoid&lt;l&gt; Monad&lt;M&gt;)
`(All [a b] (-> (lux/control/monoid;Monoid a) (lux/control/monad;Monad b) (lux/control/monad;Monad (All [c] (b (Log a c))))))`

##### (Monad&lt;Log&gt; mon)
`(All [a] (-> (lux/control/monoid;Monoid a) (lux/control/monad;Monad (Log a))))`

### Values
##### (lift-log Monoid&lt;l&gt; Monad&lt;M&gt;)
`(All [a b c] (-> (lux/control/monoid;Monoid a) (lux/control/monad;Monad b) (b c) (b (Log a c))))`

##### (log l)
```
Set the log to a particular value.
```
`(All [a] (-> a (Log a lux;Unit)))`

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

# lux/data/product

> Functionality for working with tuples (particularly 2-tuples).







### Values
##### (curry f)
`(All [a b c] (-> (-> [a b] c) a b c))`

##### (left xy)
`(All [a b] (-> [a b] a))`

##### (right xy)
`(All [a b] (-> [a b] b))`

##### (swap xy)
`(All [a b] (-> [a b] [b a]))`

##### (uncurry f)
`(All [a b c] (-> (-> a b c) [a b] c))`

# lux/data/struct/array

### Types
##### Array
Mutable arrays.
```
(type: (Array a)
  (host #Array a))
```



### Structs
##### (Eq&lt;Array&gt; Eq&lt;a&gt;)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Array a))))`

##### Fold&lt;Array&gt;
`(lux/control/fold;Fold Array)`

##### Functor&lt;Array&gt;
`(lux/control/functor;Functor Array)`

##### Monoid&lt;Array&gt;
`(All [a] (lux/control/monoid;Monoid (Array a)))`

### Values
##### (clone xs)
`(All [a] (-> (Array a) (Array a)))`

##### (copy length src-start src-array dest-start dest-array)
`(All [a] (-> lux;Nat lux;Nat (Array a) lux;Nat (Array a) (Array a)))`

##### (filter p xs)
`(All [a] (-> (-> a lux;Bool) (Array a) (Array a)))`

##### (find p xs)
`(All [a] (-> (-> a lux;Bool) (Array a) (lux;Maybe a)))`

##### (find+ p xs)
```
Just like 'find', but with access to the index of each value.
```
`(All [a] (-> (-> lux;Nat a lux;Bool) (Array a) (lux;Maybe [lux;Nat a])))`

##### (from-list xs)
`(All [a] (-> (lux;List a) (Array a)))`

##### (get i xs)
`(All [a] (-> lux;Nat (Array a) (lux;Maybe a)))`

##### (new size)
`(All [a] (-> lux;Nat (Array a)))`

##### (occupied array)
```
Finds out how many cells in an array are occupied.
```
`(All [a] (-> (Array a) lux;Nat))`

##### (put i x xs)
`(All [a] (-> lux;Nat a (Array a) (Array a)))`

##### (remove i xs)
`(All [a] (-> lux;Nat (Array a) (Array a)))`

##### (size xs)
`(All [a] (-> (Array a) lux;Nat))`

##### (to-list array)
`(All [a] (-> (Array a) (lux;List a)))`

##### (vacant array)
```
Finds out how many cells in an array are vacant.
```
`(All [a] (-> (Array a) lux;Nat))`

# lux/data/struct/dict

### Types
##### Dict
A dictionary implemented as a Hash-Array Mapped Trie (HAMT).
```
(type: (Dict k v)
  {# hash (lux/control/hash;Hash k)
   # root (Node k v)})
```



### Structs
##### (Eq&lt;Dict&gt; Eq&lt;v&gt;)
`(All [a b] (-> (lux/control/eq;Eq b) (lux/control/eq;Eq (Dict a b))))`

### Values
##### (contains? key table)
`(All [a b] (-> a (Dict a b) lux;Bool))`

##### empty?
`(All [a b] (-> (Dict a b) lux;Bool))`

##### (entries dict)
`(All [a b] (-> (Dict a b) (lux;List [a b])))`

##### (from-list Hash&lt;K&gt; kvs)
`(All [a b] (-> (lux/control/hash;Hash a) (lux;List [a b]) (Dict a b)))`

##### (get key dict)
`(All [a b] (-> a (Dict a b) (lux;Maybe b)))`

##### (keys dict)
`(All [a b] (-> (Dict a b) (lux;List a)))`

##### (merge dict2 dict1)
```
Merges 2 dictionaries.

If any collisions with keys occur, the values of dict2 will overwrite those of dict1.
```
`(All [a b] (-> (Dict a b) (Dict a b) (Dict a b)))`

##### (merge-with f dict2 dict1)
```
Merges 2 dictionaries.

If any collisions with keys occur, a new value will be computed by applying 'f' to the values of dict2 and dict1.
```
`(All [a b] (-> (-> b b b) (Dict a b) (Dict a b) (Dict a b)))`

##### (new Hash&lt;K&gt;)
`(All [a b] (-> (lux/control/hash;Hash a) (Dict a b)))`

##### (put key val dict)
`(All [a b] (-> a b (Dict a b) (Dict a b)))`

##### (put~ key val table)
```
Only puts the KV-pair if the key is not already present.
```
`(All [a b] (-> a b (Dict a b) (Dict a b)))`

##### (re-bind from-key to-key dict)
`(All [a b] (-> a a (Dict a b) (Dict a b)))`

##### (remove key dict)
`(All [a b] (-> a (Dict a b) (Dict a b)))`

##### (select keys dict)
```
Creates a sub-set of the given dict, with only the specified keys.
```
`(All [a b] (-> (lux;List a) (Dict a b) (Dict a b)))`

##### size
`(All [a b] (-> (Dict a b) lux;Nat))`

##### (update key f table)
```
Transforms the value located at key (if available), using the given function.
```
`(All [a b] (-> a (-> b b) (Dict a b) (Dict a b)))`

##### (values dict)
`(All [a b] (-> (Dict a b) (lux;List b)))`
