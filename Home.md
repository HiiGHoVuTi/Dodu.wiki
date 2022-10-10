# Welcome to the Dodu wiki!

Here you may learn how to install and use Dodu !

## Installation
you can find the executables on the [releases page](https://github.com/HiiGHoVuTi/Dodu/releases). The `Dodu` file is all you need to use the language.

## Usage

a more detailed page is in the works, but here is a quick rundown.

### The REPL

start your Dodu journey by typing the `dodu repl` command
```hs
$ Dodu repl
Dodu>
```
you can evaluate simple expressions and autocomplete using \<tab>
```hs
Dodu> 
I            *            >            iter         flat         :
K            /            >=           head         nub          ::
...
Dodu> + 1 1
2
Dodu> * 3 (- 2 4)
-6
Dodu> / 314 100
157/50
Dodu> iota 10
╭───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬────╮
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ 10 │
╰───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴────╯
```

### The Basics
The Dodu syntax is just a RPN calculator with a few extra features. Let's list them:
#### - PN (lispy) Parsing
```hs
-- 1 + (3 * 4)
+ 1 (* 3 4)
-- "hello" : "world"
: "hello" "world"
-- keep even? x : keep odd? y
: (keep even? x) (keep odd? y)
```
#### - Composition
```hs
-- (f.g)(x) or f(g(x))
(g, f) x
-- fn(x) -> add 3 (mult 4 x)
add 3, mult 4
```
#### - Variable Declaration
```hs
-- x = 3
x <- 3.
```
#### - Let Bindings
```hs
-- let x = y in z
@(x <- y.) z
```
#### - λ declarations
```hs
-- lambda x: y
\x. y
```

### Built-In Functions
*coming soon*

### Array Polymorphism
*coming soon*

### Examples
*coming soon*