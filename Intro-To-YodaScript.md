YodaScript was designed as an advanced, stack-based scripting language.

# Syntax
```
> 1 2 + print
3
```
### Postfix notation
 In order to focus on code and not on style, the language doesn't have much in the way of style, following a relatively simple postfix syntax for most things. Although there are downsides (ie - no clear indentation style), it has a number of benefits. Although I've come to like the benefits that postfix notation brings, the main reason I've kept it is because I don't feel like implementing something like an abstract syntax tree, and postfix notation is easy to parse

```
> $a 100 =
> $a 50 + print
150
```
### Lines
 YodaScript doesn't really have statements. Programs can be thought of as one large expression that gets parsed with side-effects. Nonetheless, I still recommend separating code into lines in order to improve clarity.

### Constructs
 Most languages have literals, operators and structures, however for YodaScript, there are only two things the user can type, operators and literals. Literals include obvious things like strings and numbers, but also things like variable names, things enclosed in curly braces (macros), and more. Operators include obvious things like `print` and `+`, but also things like namespace member requests, and user `define`ed values and operators.

### Implementation [missing: links to code]
 To the interpreter there are only two things: space delimited *operators* (ie- `+`, `print`, `while`, etc.) which get processed in O(1) time, and everything else would be categorized as *tokens* (ie - `"hello world"`, `{ "hi" print }` (1 token), `$obj.mem` (2 tokens), etc.), which get evaluated in O(N) time (with N being the number of tokens in the language). This concept makes it easy to evaluate code from start to finish by checking for operators (see: CodeFeed.hpp: CodeFeed.setTok()) and looking for tokens if none are found. I like this system as it allows me to provide syntax that does what's needed to add features without causing overwhelming complexity or performance hurdles.

## Values 
YodaScript operates via a small set of datatypes.

### Types
- `EMT`: Empty: No value
- `DEC`: Float: double precision floating point number
- `STR`: String: text
- `REF`: Reference: points to another value or `null`
- `IMR`: Weak Reference: reference which prevents the value it points to from changing. Attempting to change the destination value will mutate the weak reference instead. (`weak` keyword)
- `MAC`: Macro: Block of code (internally same as string)
- `INT`: Integer: GMP arbitrary-precision integer type
- `ARR`: List: An array of references to values
- `OBJ`: Object: An object is functionally equivalent to a dictionary which supports lambdas having a sense of self. In addition, special members can overload functionality.
- `LAM`: Lambda: anonymous function
- `DEF`: Defined Value: gets evaluated immediately by interpreter (how `define` works)
- `NSP`: Namespace: A scope for defined values preventing global namespace pollution

## References
References in YodaScript are implemented via C++'s `std::shared_ptr` class. Thus, when a value (or refrence) isn't referenced by anything it gets deleted automatically. When it goes out of scope.

### Variables
Variables are named references, sometimes variables are simply called references as their functionality is equivalent. Variables are created as soon as they are named. Initially they point to `empty`. Variable names start with a `$` as this is shorthand for using the `$` operator (`$a` vs. `'a' $`).

### Assignment
Variables can be assigned using the `set` operator or the `=` operator. You must use the set operator when you don't want to assign to a variable in a previous scope. You should use the set operator when you want to initialize a variable in the current scope.
```
$a 5 set
{ # change $a from the previous scope's value to 6
   $a 6 = 
} @
$a println # 6


$b 5 set
{ # create a new variable $b in current scope and set it to 6
   $b 6 set
} @
$b println # 5
```

#### Scoping
YodaScript is Dynamically scoped, that is variables in the current scope depend on the program state. Ie - if you try to use a variable that hasn't been assigned yet, it will give you empty. This is best expressed via the following example. This makes it important to give variables meaningful names and prevent relying on global variables. Perhapse in a future version of YodaScript I'll switch to using a lexical scoping system.
```
$var 5 set # set global variable var to 5
$f {
    $var 10 set # set a local variable var to 10
    $g @ # run $g in new scope
} set
$g { 
    $var println 
} set

# run g in new scope
$g @ # prints 5

# run $f in new scope which runs $g in new scope
$f @ # prints 10
```

Referencing a variable from a previous scope produces a new variable in the current scope which points to the variable in the previous scope. When you use the `=` operator, it changes the value that the previous scope points to. And when you use the set operator it changes the value of the variable in the current scope.
