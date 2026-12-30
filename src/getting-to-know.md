# Getting to Know Lean {#getting-to-know}

According to tradition, a programming language should be introduced by compiling and running a program that displays `"Hello, world!"` on the console. This simple program ensures that the language tooling is installed correctly and that the programmer is able to run the compiled code.

Since the 1970s, however, programming has changed. Today, compilers are typically integrated into text editors, and the programming environment offers feedback as the program is written. Lean is no exception: it implements an extended version of the Language Server Protocol that allows it to communicate with a text editor and provide feedback as the user types.

Languages as varied as Python, Haskell, and JavaScript offer a read-eval-print-loop (REPL), also known as an interactive toplevel or a browser console, in which expressions or statements can be entered. The language then computes and displays the result of the user's input. Lean, on the other hand, integrates these features into the interaction with the editor, providing commands that cause the text editor to display feedback integrated into the program text itself. This chapter provides a short introduction to interacting with Lean in an editor, while [Hello, World!](hello-world.md#hello-world) describes how to use Lean traditionally from the command line in batch mode.

It is best if you read this book with Lean open in your editor, following along and typing in each example. Please play with the examples, and see what happens!

## Evaluating Expressions {#evaluating}

The most important thing to understand as a programmer learning Lean is how evaluation works. Evaluation is the process of finding the value of an expression, just as one does in arithmetic. For instance, the value of \\(15 - 6\\) is \\(9\\) and the value of \\(2 × (3 + 1)\\) is \\(8\\). To find the value of the latter expression, \\(3 + 1\\) is first replaced by \\(4\\), yielding \\(2 × 4\\), which itself can be reduced to \\(8\\). Sometimes, mathematical expressions contain variables: the value of \\(x + 1\\) cannot be computed until we know what the value of \\(x\\) is. In Lean, programs are first and foremost expressions, and the primary way to think about computation is as evaluating expressions to find their values.

Most programming languages are *imperative*, where a program consists of a series of statements that should be carried out in order to find the program's result. Programs have access to mutable memory, so the value referred to by a variable can change over time. In addition to mutable state, programs may have other side effects, such as deleting files, making outgoing network connections, throwing or catching exceptions, and reading data from a database. “Side effects” is essentially a catch-all term for describing things that may happen in a program that don't follow the model of evaluating mathematical expressions.

In Lean, however, programs work the same way as mathematical expressions. Once given a value, variables cannot be reassigned. Evaluating an expression cannot have side effects. If two expressions have the same value, then replacing one with the other will not cause the program to compute a different result. This does not mean that Lean cannot be used to write `Hello, world!` to the console, but performing I/O is not a core part of the experience of using Lean in the same way. Thus, this chapter focuses on how to evaluate expressions interactively with Lean, while the next chapter describes how to write, compile, and run the `Hello, world!` program.

To ask Lean to evaluate an expression, write `#eval` before it in your editor, which will then report the result back. Typically, the result is found by putting the cursor or mouse pointer over `#eval`. For instance,

```lean
#eval 1 + 2
```

yields the value

> **Output**
>
> ```text
> 3
> ```

Lean obeys the ordinary rules of precedence and associativity for arithmetic operators. That is,

```lean
#eval 1 + 2 * 5
```

yields the value `11` rather than `15`.

While both ordinary mathematical notation and the majority of programming languages use parentheses (e.g. `f(x)`) to apply a function to its arguments, Lean simply writes the function next to its arguments (e.g. `f x`). Function application is one of the most common operations, so it pays to keep it concise. Rather than writing

```text
#eval String.append("Hello, ", "Lean!")

```

to compute `"Hello, Lean!"`, one would instead write

```lean
#eval String.append "Hello, " "Lean!"
```

where the function's two arguments are simply written next to it with spaces.

Just as the order-of-operations rules for arithmetic demand parentheses in the expression `(1 + 2) * 5`, parentheses are also necessary when a function's argument is to be computed via another function call. For instance, parentheses are required in

```lean
#eval String.append "great " (String.append "oak " "tree")
```

because otherwise the second `String.append` would be interpreted as an argument to the first, rather than as a function being passed `"oak "` and `"tree"` as arguments. The value of the inner `String.append` call must be found first, after which it can be appended to `"great "`, yielding the final value `"great oak tree"`.

Imperative languages often have two kinds of conditional: a conditional *statement* that determines which instructions to carry out based on a Boolean value, and a conditional *expression* that determines which of two expressions to evaluate based on a Boolean value. For instance, in C and C++, the conditional statement is written using `if` and `else`, while the conditional expression is written with a ternary operator in which `?` and `:` separate the condition from the branches. In Python, the conditional statement begins with `if`, while the conditional expression puts `if` in the middle. Because Lean is an expression-oriented functional language, there are no conditional statements, only conditional expressions. They are written using `if`, `then`, and `else`. For example,

```lean
String.append "it is " (if 1 > 2 then "yes" else "no")
```

evaluates to

```lean

String.append "it is " (if false then "yes" else "no")
```

which evaluates to

```lean

String.append "it is " "no"
```

which finally evaluates to `"it is no"`.

For the sake of brevity, a series of evaluation steps like this will sometimes be written with arrows between them:

```lean
String.append "it is " (if 1 > 2 then "yes" else "no")


String.append "it is " (if false then "yes" else "no")


String.append "it is " "no"


"it is no"
```

### Messages You May Meet {#evaluating-messages}

Asking Lean to evaluate a function application that is missing an argument will lead to an error message. In particular, the example

```lean
#eval String.append "it is "
```

yields a quite long error message:

> **Lean Error**
>
> ```text
> Could not synthesize a `ToExpr`, `Repr`, or `ToString` instance for type
>   String → String
> ```

This message occurs because Lean functions that are applied to only some of their arguments return new functions that are waiting for the rest of the arguments. Lean cannot display functions to users, and thus returns an error when asked to do so.

### Exercises {#evaluating-exercises}

What are the values of the following expressions? Work them out by hand, then enter them into Lean to check your work.

- `42 + 19`
- `String.append "A" (String.append "B" "C")`
- `String.append (String.append "A" "B") "C"`
- `if 3 == 3 then 5 else 7`
- `if 3 == 4 then "equal" else "not equal"`

## Types {#getting-to-know-types}

Types classify programs based on the values that they can compute. Types serve a number of roles in a program:

1. They allow the compiler to make decisions about the in-memory representation of a value.
2. They help programmers to communicate their intent to others, serving as a lightweight specification for the inputs and outputs of a function. The compiler ensures that the program adheres to this specification.
3. They prevent various potential mistakes, such as adding a number to a string, and thus reduce the number of tests that are necessary for a program.
4. They help the Lean compiler automate the production of auxiliary code that can save boilerplate.

Lean's type system is unusually expressive. Types can encode strong specifications like “this sorting function returns a permutation of its input” and flexible specifications like “this function has different return types, depending on the value of its argument”. The type system can even be used as a full-blown logic for proving mathematical theorems. This cutting-edge expressive power doesn't make simpler types unnecessary, however, and understanding these simpler types is a prerequisite for using the more advanced features.

Every program in Lean must have a type. In particular, every expression must have a type before it can be evaluated. In the examples so far, Lean has been able to discover a type on its own, but it is sometimes necessary to provide one. This is done using the colon operator inside parentheses:

```lean
#eval (1 + 2 : Nat)
```

Here, `Nat` is the type of *natural numbers*, which are arbitrary-precision unsigned integers. In Lean, `Nat` is the default type for non-negative integer literals. This default type is not always the best choice. In C, unsigned integers underflow to the largest representable numbers when subtraction would otherwise yield a result less than zero. `Nat`, however, can represent arbitrarily-large unsigned numbers, so there is no largest number to underflow to. Thus, subtraction on `Nat` returns `zero` when the answer would have otherwise been negative. For instance,

```lean
#eval (1 - 2 : Nat)
```

evaluates to `0` rather than `-1`. To use a type that can represent the negative integers, provide it directly:

```lean
#eval (1 - 2 : Int)
```

With this type, the result is `-1`, as expected.

To check the type of an expression without evaluating it, use `#check` instead of `#eval`. For instance:

```lean
#check (1 - 2 : Int)
```

reports `1 - 2 : Int` without actually performing the subtraction.

When a program can't be given a type, an error is returned from both `#check` and `#eval`. For instance:

```lean
#check String.append ["hello", " "] "world"
```

outputs

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   ["hello", " "]
> has type
>   List String
> but is expected to have type
>   String
> in the application
>   String.append ["hello", " "]
> ```

because the first argument to `String.append` is expected to be a string, but a list of strings was provided instead.

## Functions and Definitions {#functions-and-definitions}

In Lean, definitions are introduced using the `def` keyword. For instance, to define the name `hello` to refer to the string `"Hello"`, write:

```lean
def hello := "Hello"
```

In Lean, new names are defined using the colon-equal operator `:=` rather than `=`. This is because `=` is used to describe equalities between existing expressions, and using two different operators helps prevent confusion.

In the definition of `hello`, the expression `"Hello"` is simple enough that Lean is able to determine the definition's type automatically. However, most definitions are not so simple, so it will usually be necessary to add a type. This is done using a colon after the name being defined:

```lean
def lean : String := "Lean"
```

Now that the names have been defined, they can be used, so

```lean
#eval String.append hello (String.append " " lean)
```

outputs

> **Output**
>
> ```text
> "Hello Lean"
> ```

In Lean, defined names may only be used after their definitions.

In many languages, definitions of functions use a different syntax than definitions of other values. For instance, Python function definitions begin with the `def` keyword, while other definitions are defined with an equals sign. In Lean, functions are defined using the same `def` keyword as other values. Nonetheless, definitions such as `hello` introduce names that refer *directly* to their values, rather than to zero-argument functions that return equivalent results each time they are called.

### Defining Functions {#defining-functions}

There are a variety of ways to define functions in Lean. The simplest is to place the function's arguments before the definition's type, separated by spaces. For instance, a function that adds one to its argument can be written:

```lean
def add1 (n : Nat) : Nat := n + 1
```

Testing this function with `#eval` gives `8`, as expected:

```lean
#eval add1 7
```

Just as functions are applied to multiple arguments by writing spaces between each argument, functions that accept multiple arguments are defined with spaces between the arguments' names and types. The function `maximum`, whose result is equal to the greatest of its two arguments, takes two `Nat` arguments `n` and `k` and returns a `Nat`.

```lean
def maximum (n : Nat) (k : Nat) : Nat :=
  if n < k then
    k
  else n
```

Similarly, the function `spaceBetween` joins two strings with a space between them.

```lean
def spaceBetween (before : String) (after : String) : String :=
  String.append before (String.append " " after)
```

When a defined function like `maximum` has been provided with its arguments, the result is determined by first replacing the argument names with the provided values in the body, and then evaluating the resulting body. For example:

```lean
maximum (5 + 8) (2 * 7)


maximum 13 14


if 13 < 14 then 14 else 13


14
```

Expressions that evaluate to natural numbers, integers, and strings have types that say this (`Nat`, `Int`, and `String`, respectively). This is also true of functions. A function that accepts a `Nat` and returns a `Bool` has type `Nat → Bool`, and a function that accepts two `Nat`s and returns a `Nat` has type `Nat → Nat → Nat`.

As a special case, Lean returns a function's signature when its name is used directly with `#check`. Entering `#check add1` yields `add1 (n : Nat) : Nat`. However, Lean can be “tricked” into showing the function's type by writing the function's name in parentheses, which causes the function to be treated as an ordinary expression, so `#check (add1)` yields `add1 : Nat → Nat` and `#check (maximum)` yields `maximum : Nat → Nat → Nat`. This arrow can also be written with an ASCII alternative arrow `->`, so the preceding function types can be written `example : Nat -> Nat := add1` and `example : Nat -> Nat -> Nat := maximum`, respectively.

Behind the scenes, all functions actually expect precisely one argument. Functions like `maximum` that seem to take more than one argument are in fact functions that take one argument and then return a new function. This new function takes the next argument, and the process continues until no more arguments are expected. This can be seen by providing one argument to a multiple-argument function: `#check maximum 3` yields `maximum 3 : Nat → Nat` and `#check spaceBetween "Hello "` yields `spaceBetween "Hello " : String → String`. Using a function that returns a function to implement multiple-argument functions is called *currying* after the mathematician Haskell Curry. Function arrows associate to the right, which means that `Nat → Nat → Nat` should be parenthesized `Nat → (Nat → Nat)`.

#### Exercises {#function-definition-exercises}

- Define the function `joinStringsWith` with type `String → String → String → String` that creates a new string by placing its first argument between its second and third arguments. `joinStringsWith ", " "one" "and another"` should evaluate to `"one, and another"`.
- What is the type of `joinStringsWith ": "`? Check your answer with Lean.
- Define a function `volume` with type `Nat → Nat → Nat → Nat` that computes the volume of a rectangular prism with the given height, width, and depth.

### Defining Types {#defining-types}

Most typed programming languages have some means of defining aliases for types, such as C's `typedef`. In Lean, however, types are a first-class part of the language—they are expressions like any other. This means that definitions can refer to types just as well as they can refer to other values.

For example, if `String` is too much to type, a shorter abbreviation `Str` can be defined:

```lean
def Str : Type := String
```

It is then possible to use `Str` as a definition's type instead of `String`:

```lean
def aStr : Str := "This is a string."
```

The reason this works is that types follow the same rules as the rest of Lean. Types are expressions, and in an expression, a defined name can be replaced with its definition. Because `Str` has been defined to mean `String`, the definition of `aStr` makes sense.

#### Messages You May Meet {#abbrev-vs-def}

Experimenting with using definitions for types is made more complicated by the way that Lean supports overloaded integer literals. If `Nat` is too short, a longer name `NaturalNumber` can be defined:

```lean
def NaturalNumber : Type := Nat
```

However, using `NaturalNumber` as a definition's type instead of `Nat` does not have the expected effect. In particular, the definition:

```lean
def thirtyEight : NaturalNumber := 38
```

results in the following error:

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   OfNat NaturalNumber 38
> numerals are polymorphic in Lean, but the numeral `38` cannot be used in a context where the expected type is
>   NaturalNumber
> due to the absence of the instance above
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

This error occurs because Lean allows number literals to be *overloaded*. When it makes sense to do so, natural number literals can be used for new types, just as if those types were built in to the system. This is part of Lean's mission of making it convenient to represent mathematics, and different branches of mathematics use number notation for very different purposes. The specific feature that allows this overloading does not replace all defined names with their definitions before looking for overloading, which is what leads to the error message above.

One way to work around this limitation is by providing the type `Nat` on the right-hand side of the definition, causing `Nat`'s overloading rules to be used for `38`:

```lean
def thirtyEight : NaturalNumber := (38 : Nat)
```

The definition is still type-correct because `NaturalNumber` is the same type as `Nat`—by definition!

Another solution is to define an overloading for `NaturalNumber` that works equivalently to the one for `Nat`. This requires more advanced features of Lean, however.

Finally, defining the new name for `Nat` using `abbrev` instead of `def` allows overloading resolution to replace the defined name with its definition. Definitions written using `abbrev` are always unfolded. For instance,

```lean
abbrev N : Type := Nat
```

and

```lean
def thirtyNine : N := 39
```

are accepted without issue.

Behind the scenes, some definitions are internally marked as being unfoldable during overload resolution, while others are not. Definitions that are to be unfolded are called *reducible*. Control over reducibility is essential to allow Lean to scale: fully unfolding all definitions can result in very large types that are slow for a machine to process and difficult for users to understand. Definitions produced with `abbrev` are marked as reducible.

## Structures {#structures}

The first step in writing a program is usually to identify the problem domain's concepts, and then find suitable representations for them in code. Sometimes, a domain concept is a collection of other, simpler, concepts. In that case, it can be convenient to group these simpler components together into a single “package”, which can then be given a meaningful name. In Lean, this is done using *structures*, which are analogous to `struct`s in C or Rust and `record`s in C#.

Defining a structure introduces a completely new type to Lean that can't be reduced to any other type. This is useful because multiple structures might represent different concepts that nonetheless contain the same data. For instance, a point might be represented using either Cartesian or polar coordinates, each being a pair of floating-point numbers. Defining separate structures prevents API clients from confusing one for another.

Lean's floating-point number type is called `Float`, and floating-point numbers are written in the usual notation.

```lean
#check 1.2
```

> **Output**
>
> ```text
> 1.2 : Float
> ```

```lean
#check -454.2123215
```

> **Output**
>
> ```text
> -454.2123215 : Float
> ```

```lean
#check 0.0
```

> **Output**
>
> ```text
> 0.0 : Float
> ```

When floating point numbers are written with the decimal point, Lean will infer the type `Float`. If they are written without it, then a type annotation may be necessary.

```lean
#check 0
```

> **Output**
>
> ```text
> 0 : Nat
> ```

```lean
#check (0 : Float)
```

> **Output**
>
> ```text
> 0 : Float
> ```

A Cartesian point is a structure with two `Float` fields, called `x` and `y`. This is declared using the `structure` keyword.

```lean
structure Point where
  x : Float
  y : Float
```

After this declaration, `Point` is a new structure type. The typical way to create a value of a structure type is to provide values for all of its fields inside of curly braces. The origin of a Cartesian plane is where `x` and `y` are both zero:

```lean
def origin : Point := { x := 0.0, y := 0.0 }
```

The result of `#eval origin` looks very much like the definition of `origin`.

> **Output**
>
> ```text
> { x := 0.000000, y := 0.000000 }
> ```

Because structures exist to “bundle up” a collection of data, naming it and treating it as a single unit, it is also important to be able to extract the individual fields of a structure. This is done using dot notation, as in C, Python, Rust, or JavaScript.

```lean
#eval origin.x
```

> **Output**
>
> ```text
> 0.000000
> ```

```lean
#eval origin.y
```

> **Output**
>
> ```text
> 0.000000
> ```

This can be used to define functions that take structures as arguments. For instance, addition of points is performed by adding the underlying coordinate values. It should be the case that

```lean
#eval addPoints { x := 1.5, y := 32 } { x := -8, y := 0.2 }
```

yields

> **Output**
>
> ```text
> { x := -6.500000, y := 32.200000 }
> ```

The function itself takes two `Point`s as arguments, called `p1` and `p2`. The resulting point is based on the `x` and `y` fields of both `p1` and `p2`:

```lean
def addPoints (p1 : Point) (p2 : Point) : Point :=
  { x := p1.x + p2.x, y := p1.y + p2.y }
```

Similarly, the distance between two points, which is the square root of the sum of the squares of the differences in their `x` and `y` components, can be written:

```lean
def distance (p1 : Point) (p2 : Point) : Float :=
  Float.sqrt (((p2.x - p1.x) ^ 2.0) + ((p2.y - p1.y) ^ 2.0))
```

For example, the distance between \\((1, 2)\\) and \\((5, -1)\\) is \\(5\\):

```lean
#eval distance { x := 1.0, y := 2.0 } { x := 5.0, y := -1.0 }
```

> **Output**
>
> ```text
> 5.000000
> ```

Multiple structures may have fields with the same names. A three-dimensional point datatype may share the fields `x` and `y`, and be instantiated with the same field names:

```lean
structure Point3D where
  x : Float
  y : Float
  z : Float
```

```lean
def origin3D : Point3D := { x := 0.0, y := 0.0, z := 0.0 }
```

This means that the structure's expected type must be known in order to use the curly-brace syntax. If the type is not known, Lean will not be able to instantiate the structure. For example,

```lean
#check { x := 0.0, y := 0.0 }
```

leads to the error

> **Lean Error**
>
> ```text
> invalid {...} notation, expected type is not known
> ```

As usual, the situation can be remedied by providing a type annotation.

```lean
#check ({ x := 0.0, y := 0.0 } : Point)
```

> **Output**
>
> ```text
> { x := 0.0, y := 0.0 } : Point
> ```

To make programs more concise, Lean also allows the structure type annotation inside the curly braces.

```lean
#check { x := 0.0, y := 0.0 : Point}
```

> **Output**
>
> ```text
> { x := 0.0, y := 0.0 } : Point
> ```

### Updating Structures {#updating-structures}

Imagine a function `zeroX` that replaces the `x` field of a `Point` with `0`. In most programming language communities, this sentence would mean that the memory location pointed to by `x` was to be overwritten with a new value. However, Lean is a functional programming language. In functional programming communities, what is almost always meant by this kind of statement is that a fresh `Point` is allocated with the `x` field pointing to the new value, and all other fields pointing to the original values from the input. One way to write `zeroX` is to follow this description literally, filling out the new value for `x` and manually transferring `y`:

```lean
def zeroX (p : Point) : Point :=
  { x := 0, y := p.y }
```

This style of programming has drawbacks, however. First off, if a new field is added to a structure, then every site that updates any field at all must be updated, causing maintenance difficulties. Secondly, if the structure contains multiple fields with the same type, then there is a real risk of copy-paste coding leading to field contents being duplicated or switched. Finally, the program becomes long and bureaucratic.

Lean provides a convenient syntax for replacing some fields in a structure while leaving the others alone. This is done by using the `with` keyword in a structure initialization. The source of unchanged fields occurs before the `with`, and the new fields occur after. For example, `zeroX` can be written with only the new `x` value:

```lean
def zeroX (p : Point) : Point :=
  { p with x := 0 }
```

Remember that this structure update syntax does not modify existing values—it creates new values that share some fields with old values. Given the point `fourAndThree`:

```lean
def fourAndThree : Point :=
  { x := 4.3, y := 3.4 }
```

evaluating it, then evaluating an update of it using `zeroX`, then evaluating it again yields the original value:

```lean
#eval fourAndThree
```

> **Output**
>
> ```text
> { x := 4.300000, y := 3.400000 }
> ```

```lean
#eval zeroX fourAndThree
```

> **Output**
>
> ```text
> { x := 0.000000, y := 3.400000 }
> ```

```lean
#eval fourAndThree
```

> **Output**
>
> ```text
> { x := 4.300000, y := 3.400000 }
> ```

One consequence of the fact that structure updates do not modify the original structure is that it becomes easier to reason about cases where the new value is computed from the old one. All references to the old structure continue to refer to the same field values in all of the new values provided.

### Behind the Scenes {#behind-the-scenes}

Every structure has a *constructor*. Here, the term “constructor” may be a source of confusion. Unlike constructors in languages such as Java or Python, constructors in Lean are not arbitrary code to be run when a datatype is initialized. Instead, constructors simply gather the data to be stored in the newly-allocated data structure. It is not possible to provide a custom constructor that pre-processes data or rejects invalid arguments. This is really a case of the word “constructor” having different, but related, meanings in the two contexts.

By default, the constructor for a structure named `S` is named `S.mk`. Here, `S` is a namespace qualifier, and `mk` is the name of the constructor itself. Instead of using curly-brace initialization syntax, the constructor can also be applied directly.

```lean
#check Point.mk 1.5 2.8
```

However, this is not generally considered to be good Lean style, and Lean even returns its feedback using the standard structure initializer syntax.

> **Output**
>
> ```text
> { x := 1.5, y := 2.8 } : Point
> ```

Constructors have function types, which means they can be used anywhere that a function is expected. For instance, `Point.mk` is a function that accepts two `Float`s (respectively `x` and `y`) and returns a new `Point`.

```lean
#check (Point.mk)
```

> **Output**
>
> ```text
> Point.mk : Float → Float → Point
> ```

To override a structure's constructor name, write it with two colons at the beginning. For instance, to use `Point.point` instead of `Point.mk`, write:

```lean
structure Point where
  point ::
  x : Float
  y : Float
```

In addition to the constructor, an accessor function is defined for each field of a structure. These have the same name as the field, in the structure's namespace. For `Point`, accessor functions `Point.x` and `Point.y` are generated.

```lean
#check (Point.x)
```

> **Output**
>
> ```text
> Point.x : Point → Float
> ```

```lean
#check (Point.y)
```

> **Output**
>
> ```text
> Point.y : Point → Float
> ```

In fact, just as the curly-braced structure construction syntax is converted to a call to the structure's constructor behind the scenes, the syntax `x` in the prior definition of `addPoints` is converted into a call to the `x` accessor. That is, `#eval origin.x` and `#eval Point.x origin` both yield

> **Output**
>
> ```text
> 0.000000
> ```

Accessor dot notation is usable with more than just structure fields. It can also be used for functions that take any number of arguments. More generally, accessor notation has the form `TARGET.f ARG1 ARG2 ...`. If `TARGET` has type `T`, the function named `T.f` is called. `TARGET` becomes its leftmost argument of type `T`, which is often but not always the first one, and `ARG1 ARG2 ...` are provided in order as the remaining arguments. For instance, `String.append` can be invoked from a string with accessor notation, even though `String` is not a structure with an `append` field.

```lean
#eval "one string".append " and another"
```

> **Output**
>
> ```text
> "one string and another"
> ```

In that example, `TARGET` represents `"one string"` and `ARG1` represents `" and another"`.

The function `Point.modifyBoth` (that is, `modifyBoth` defined in the `Point` namespace) applies a function to both fields in a `Point`:

```lean
def Point.modifyBoth (f : Float → Float) (p : Point) : Point :=
  { x := f p.x, y := f p.y }
```

Even though the `Point` argument comes after the function argument, it can be used with dot notation as well:

```lean
#eval fourAndThree.modifyBoth Float.floor
```

> **Output**
>
> ```text
> { x := 4.000000, y := 3.000000 }
> ```

In this case, `TARGET` represents `fourAndThree`, while `ARG1` is `Float.floor`. This is because the target of the accessor notation is used as the first argument in which the type matches, not necessarily the first argument.

### Exercises {#structure-exercises}

- Define a structure named `RectangularPrism` that contains the height, width, and depth of a rectangular prism, each as a `Float`.
- Define a function named `volume : RectangularPrism → Float` that computes the volume of a rectangular prism.
- Define a structure named `Segment` that represents a line segment by its endpoints, and define a function `length : Segment → Float` that computes the length of a line segment. `Segment` should have at most two fields.
- Which names are introduced by the declaration of `RectangularPrism`?
- Which names are introduced by the following declarations of `Hamster` and `Book`? What are their types?

  ```lean
  structure Hamster where
    name : String
    fluffy : Bool
  ```

  ```lean
  structure Book where
    makeBook ::
    title : String
    author : String
    price : Float
  ```

## Datatypes and Patterns {#datatypes-and-patterns}

Structures enable multiple independent pieces of data to be combined into a coherent whole that is represented by a brand new type. Types such as structures that group together a collection of values are called *product types*. Many domain concepts, however, can't be naturally represented as structures. For instance, an application might need to track user permissions, where some users are document owners, some may edit documents, and others may only read them. A calculator has a number of binary operators, such as addition, subtraction, and multiplication. Structures do not provide an easy way to encode multiple choices.

Similarly, while a structure is an excellent way to keep track of a fixed set of fields, many applications require data that may contain an arbitrary number of elements. Most classic data structures, such as trees and lists, have a recursive structure, where the tail of a list is itself a list, or where the left and right branches of a binary tree are themselves binary trees. In the aforementioned calculator, the structure of expressions themselves is recursive. The summands in an addition expression may themselves be multiplication expressions, for instance.

Datatypes that allow choices are called *sum types* and datatypes that can include instances of themselves are called *recursive datatypes*. Recursive sum types are called *inductive datatypes*, because mathematical induction may be used to prove statements about them. When programming, inductive datatypes are consumed through pattern matching and recursive functions.

Many of the built-in types are actually inductive datatypes in the standard library. For instance, `Bool` is an inductive datatype:

```lean
inductive Bool where
  | false : Bool
  | true : Bool
```

This definition has two main parts. The first line provides the name of the new type (`Bool`), while the remaining lines each describe a constructor. As with constructors of structures, constructors of inductive datatypes are mere inert receivers of and containers for other data, rather than places to insert arbitrary initialization and validation code. Unlike structures, inductive datatypes may have multiple constructors. Here, there are two constructors, `true` and `false`, and neither takes any arguments. Just as a structure declaration places its names in a namespace named after the declared type, an inductive datatype places the names of its constructors in a namespace. In the Lean standard library, `true` and `false` are re-exported from this namespace so that they can be written alone, rather than as `Bool.true` and `Bool.false`, respectively.

From a data modeling perspective, inductive datatypes are used in many of the same contexts where a sealed abstract class might be used in other languages. In languages like C# or Java, one might write a similar definition of `Bool`:

```text
abstract class Bool {}
class True : Bool {}
class False : Bool {}

```

However, the specifics of these representations are fairly different. In particular, each non-abstract class creates both a new type and new ways of allocating data. In the object-oriented example, `True` and `False` are both types that are more specific than `Bool`, while the Lean definition introduces only the new type `Bool`.

The type `Nat` of non-negative integers is an inductive datatype:

```lean
inductive Nat where
  | zero : Nat
  | succ (n : Nat) : Nat
```

Here, `zero` represents 0, while `succ` represents the successor of some other number. The `Nat` mentioned in `succ`'s declaration is the very type `Nat` that is in the process of being defined. *Successor* means “one greater than”, so the successor of five is six and the successor of 32,185 is 32,186. Using this definition, `4` is represented as `Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))`. This definition is almost like the definition of `Bool` with slightly different names. The only real difference is that `succ` is followed by `(n : Nat)`, which specifies that the constructor `succ` takes an argument of type `Nat` which happens to be named `n`. The names `zero` and `succ` are in a namespace named after their type, so they must be referred to as `Nat.zero` and `Nat.succ`, respectively.

Argument names, such as `n`, may occur in Lean's error messages and in feedback provided when writing mathematical proofs. Lean also has an optional syntax for providing arguments by name. Generally, however, the choice of argument name is less important than the choice of a structure field name, as it does not form as large a part of the API.

In C# or Java, `Nat` could be defined as follows:

```text
abstract class Nat {}
class Zero : Nat {}
class Succ : Nat {
    public Nat n;
    public Succ(Nat pred) {
        n = pred;
    }
}

```

Just as in the `Bool` example above, this defines more types than the Lean equivalent. Additionally, this example highlights how Lean datatype constructors are much more like subclasses of an abstract class than they are like constructors in C# or Java, as the constructor shown here contains initialization code to be executed.

Sum types are also similar to using a string tag to encode discriminated unions in TypeScript. In TypeScript, `Nat` could be defined as follows:

```text
interface Zero {
    tag: "zero";
}

interface Succ {
    tag: "succ";
    predecessor: Nat;
}

type Nat = Zero | Succ;

```

Just like C# and Java, this encoding ends up with more types than in Lean, because `Zero` and `Succ` are each a type on their own. It also illustrates that Lean constructors correspond to objects in JavaScript or TypeScript that include a tag that identifies the contents.

### Pattern Matching {#pattern-matching}

In many languages, these kinds of data are consumed by first using an instance-of operator to check which subclass has been received and then reading the values of the fields that are available in the given subclass. The instance-of check determines which code to run, ensuring that the data needed by this code is available, while the fields themselves provide the data. In Lean, both of these purposes are simultaneously served by *pattern matching*.

An example of a function that uses pattern matching is `isZero`, which is a function that returns `true` when its argument is `Nat.zero`, or false otherwise.

```lean
def isZero (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => false
```

The `match` expression is provided the function's argument `n` for destructuring. If `n` was constructed by `Nat.zero`, then the first branch of the pattern match is taken, and the result is `true`. If `n` was constructed by `Nat.succ`, then the second branch is taken, and the result is `false`.

Step-by-step, evaluation of `isZero Nat.zero` proceeds as follows:

```lean

match Nat.zero with
| Nat.zero => true
| Nat.succ k => false
```

Evaluation of `isZero 5` proceeds similarly:

```lean
isZero 5


isZero (Nat.succ (Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))))


match Nat.succ (Nat.succ (Nat.succ (Nat.succ (Nat.succ Nat.zero)))) with
| Nat.zero => true
| Nat.succ k => false


false
```

The `k` in the second branch of the pattern in `isZero` is not decorative. It makes the `Nat` that is the argument to `Nat.succ` visible, with the provided name. That smaller number can then be used to compute the final result of the expression.

Just as the successor of some number \\(n\\) is one greater than \\(n\\) (that is, \\(n + 1\\)), the predecessor of a number is one less than it. If `pred` is a function that finds the predecessor of a `Nat`, then it should be the case that the following examples find the expected result:

```lean
#eval pred 5
```

> **Output**
>
> ```text
> 4
> ```

```lean
#eval pred 839
```

> **Output**
>
> ```text
> 838
> ```

Because `Nat` cannot represent negative numbers, `Nat.zero` is a bit of a conundrum. Usually, when working with `Nat`, operators that would ordinarily produce a negative number are redefined to produce `zero` itself:

```lean
#eval pred 0
```

> **Output**
>
> ```text
> 0
> ```

To find the predecessor of a `Nat`, the first step is to check which constructor was used to create it. If it was `Nat.zero`, then the result is `Nat.zero`. If it was `Nat.succ`, then the name `k` is used to refer to the `Nat` underneath it. And this `Nat` is the desired predecessor, so the result of the `Nat.succ` branch is `k`.

```lean
def pred (n : Nat) : Nat :=
  match n with
  | Nat.zero => Nat.zero
  | Nat.succ k => k
```

Applying this function to `5` yields the following steps:

```lean
pred 5


pred (Nat.succ 4)


match Nat.succ 4 with
| Nat.zero => Nat.zero
| Nat.succ k => k


4
```

Pattern matching can be used with structures as well as with sum types. For instance, a function that extracts the third dimension from a `Point3D` can be written as follows:

```lean
def depth (p : Point3D) : Float :=
  match p with
  | { x:= h, y := w, z := d } => d
```

In this case, it would have been much simpler to just use the `Point3D.z` accessor, but structure patterns are occasionally the simplest way to write a function.

### Recursive Functions {#recursive-functions}

Definitions that refer to the name being defined are called *recursive definitions*. Inductive datatypes are allowed to be recursive; indeed, `Nat` is an example of such a datatype because `succ` demands another `Nat`. Recursive datatypes can represent arbitrarily large data, limited only by technical factors like available memory. Just as it would be impossible to write down one constructor for each natural number in the datatype definition, it is also impossible to write down a pattern match case for each possibility.

Recursive datatypes are nicely complemented by recursive functions. A simple recursive function over `Nat` checks whether its argument is even. In this case, `Nat.zero` is even. Non-recursive branches of the code like this one are called *base cases*. The successor of an odd number is even, and the successor of an even number is odd. This means that a number built with `Nat.succ` is even if and only if its argument is not even.

```lean
def even (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (even k)
```

This pattern of thought is typical for writing recursive functions on `Nat`. First, identify what to do for `Nat.zero`. Then, determine how to transform a result for an arbitrary `Nat` into a result for its successor, and apply this transformation to the result of the recursive call. This pattern is called *structural recursion*.

Unlike many languages, Lean ensures by default that every recursive function will eventually reach a base case. From a programming perspective, this rules out accidental infinite loops. But this feature is especially important when proving theorems, where infinite loops cause major difficulties. A consequence of this is that Lean will not accept a version of `even` that attempts to invoke itself recursively on the original number:

```lean
def evenLoops (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (evenLoops n)
```

The important part of the error message is that Lean could not determine that the recursive function always reaches a base case (because it doesn't).

> **Lean Error**
>
> ```text
> fail to show termination for
>   evenLoops
> with errors
> failed to infer structural recursion:
> Not considering parameter n of evenLoops:
>   it is unchanged in the recursive calls
> no parameters suitable for structural recursion
>
> well-founded recursion cannot be used, `evenLoops` does not take any (non-fixed) arguments
> ```

Even though addition takes two arguments, only one of them needs to be inspected. To add zero to a number \\(n\\), just return \\(n\\). To add the successor of \\(k\\) to \\(n\\), take the successor of the result of adding \\(k\\) to \\(n\\).

```lean
def plus (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => n
  | Nat.succ k' => Nat.succ (plus n k')
```

In the definition of `plus`, the name `k'` is chosen to indicate that it is connected to, but not identical with, the argument `k`. For instance, walking through the evaluation of `plus 3 2` yields the following steps:

```lean
plus 3 2


plus 3 (Nat.succ (Nat.succ Nat.zero))


match Nat.succ (Nat.succ Nat.zero) with
| Nat.zero => 3
| Nat.succ k' => Nat.succ (plus 3 k')


Nat.succ (plus 3 (Nat.succ Nat.zero))


Nat.succ (match Nat.succ Nat.zero with
| Nat.zero => 3
| Nat.succ k' => Nat.succ (plus 3 k'))


Nat.succ (Nat.succ (plus 3 Nat.zero))


Nat.succ (Nat.succ (match Nat.zero with
| Nat.zero => 3
| Nat.succ k' => Nat.succ (plus 3 k')))


Nat.succ (Nat.succ 3)


5
```

One way to think about addition is that \\(n + k\\) applies `Nat.succ` \\(k\\) times to \\(n\\). Similarly, multiplication \\(n × k\\) adds \\(n\\) to itself \\(k\\) times and subtraction \\(n - k\\) takes \\(n\\)'s predecessor \\(k\\) times.

```lean
def times (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => Nat.zero
  | Nat.succ k' => plus n (times n k')
```

```lean
def minus (n : Nat) (k : Nat) : Nat :=
  match k with
  | Nat.zero => n
  | Nat.succ k' => pred (minus n k')
```

Not every function can be easily written using structural recursion. The understanding of addition as iterated `Nat.succ`, multiplication as iterated addition, and subtraction as iterated predecessor suggests an implementation of division as iterated subtraction. In this case, if the numerator is less than the divisor, the result is zero. Otherwise, the result is the successor of dividing the numerator minus the divisor by the divisor.

```lean
def div (n : Nat) (k : Nat) : Nat :=
  if n < k then
    0
  else Nat.succ (div (n - k) k)
```

As long as the second argument is not `0`, this program terminates, as it always makes progress towards the base case. However, it is not structurally recursive, because it doesn't follow the pattern of finding a result for zero and transforming a result for a smaller `Nat` into a result for its successor. In particular, the recursive invocation of the function is applied to the result of another function call, rather than to an input constructor's argument. Thus, Lean rejects it with the following message:

> **Lean Error**
>
> ```text
> fail to show termination for
>   div
> with errors
> failed to infer structural recursion:
> Not considering parameter k of div:
>   it is unchanged in the recursive calls
> Cannot use parameter n:
>   failed to eliminate recursive application
>     div (n - k) k
>
>
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> k n : Nat
> h✝ : ¬n < k
> ⊢ n - k < n
> ```

This message means that `div` requires a manual proof of termination. This topic is explored in [the final chapter](programming-proving-and-performance.md#division-as-iterated-subtraction).

## Polymorphism {#polymorphism}

Just as in most languages, types in Lean can take arguments. For instance, the type `List Nat` describes lists of natural numbers, `List String` describes lists of strings, and `List (List Point)` describes lists of lists of points. This is very similar to `List<Nat>`, `List<String>`, or `List<List<Point>>` in a language like C# or Java. Just as Lean uses a space to pass an argument to a function, it uses a space to pass an argument to a type.

In functional programming, the term *polymorphism* typically refers to datatypes and definitions that take types as arguments. This is different from the object-oriented programming community, where the term typically refers to subclasses that may override some behavior of their superclass. In this book, “polymorphism” always refers to the first sense of the word. These type arguments can be used in the datatype or definition, which allows the same datatype or definition to be used with any type that results from replacing the arguments' names with some other types.

The `Point` structure requires that both the `x` and `y` fields are `Float`s. There is, however, nothing about points that require a specific representation for each coordinate. A polymorphic version of `Point`, called `PPoint`, can take a type as an argument, and then use that type for both fields:

```lean
structure PPoint (α : Type) where
  x : α
  y : α
```

Just as a function definition's arguments are written immediately after the name being defined, a structure's arguments are written immediately after the structure's name. It is customary to use Greek letters to name type arguments in Lean when no more specific name suggests itself. `Type` is a type that describes other types, so `Nat`, `List String`, and `PPoint Int` all have type `Type`.

Just like `List`, `PPoint` can be used by providing a specific type as its argument:

```lean
def natOrigin : PPoint Nat :=
  { x := Nat.zero, y := Nat.zero }
```

In this example, both fields are expected to be `Nat`s. Just as a function is called by replacing its argument variables with its argument values, providing `PPoint` with the type `Nat` as an argument yields a structure in which the fields `x` and `y` have the type `Nat`, because the argument name `α` has been replaced by the argument type `Nat`. Types are ordinary expressions in Lean, so passing arguments to polymorphic types (like `PPoint`) doesn't require any special syntax.

Definitions may also take types as arguments, which makes them polymorphic. The function `replaceX` replaces the `x` field of a `PPoint` with a new value. In order to allow `replaceX` to work with *any* polymorphic point, it must be polymorphic itself. This is achieved by having its first argument be the type of the point's fields, with later arguments referring back to the first argument's name.

```lean
def replaceX (α : Type) (point : PPoint α) (newX : α) : PPoint α :=
  { point with x := newX }
```

In other words, when the types of the arguments `point` and `newX` mention `α`, they are referring to *whichever type was provided as the first argument*. This is similar to the way that function argument names refer to the values that were provided when they occur in the function's body.

This can be seen by asking Lean to check the type of `replaceX`, and then asking it to check the type of `replaceX Nat`.

```lean
#check (replaceX)
```

> **Output**
>
> ```text
> replaceX : (α : Type) → PPoint α → α → PPoint α
> ```

This function type includes the *name* of the first argument, and later arguments in the type refer back to this name. Just as the value of a function application is found by replacing the argument name with the provided argument value in the function's body, the type of a function application is found by replacing the argument's name with the provided value in the function's return type. Providing the first argument, `Nat`, causes all occurrences of `α` in the remainder of the type to be replaced with `Nat`:

```lean
#check replaceX Nat
```

> **Output**
>
> ```text
> replaceX Nat : PPoint Nat → Nat → PPoint Nat
> ```

Because the remaining arguments are not explicitly named, no further substitution occurs as more arguments are provided:

```lean
#check replaceX Nat natOrigin
```

> **Output**
>
> ```text
> replaceX Nat natOrigin : Nat → PPoint Nat
> ```

```lean
#check replaceX Nat natOrigin 5
```

> **Output**
>
> ```text
> replaceX Nat natOrigin 5 : PPoint Nat
> ```

The fact that the type of the whole function application expression was determined by passing a type as an argument has no bearing on the ability to evaluate it.

```lean
#eval replaceX Nat natOrigin 5
```

> **Output**
>
> ```text
> { x := 5, y := 0 }
> ```

Polymorphic functions work by taking a named type argument and having later types refer to the argument's name. However, there's nothing special about type arguments that allows them to be named. Given a datatype that represents positive or negative signs:

```lean
inductive Sign where
  | pos
  | neg
```

it is possible to write a function whose argument is a sign. If the argument is positive, the function returns a `Nat`, while if it's negative, it returns an `Int`:

```lean
def posOrNegThree (s : Sign) :
    match s with | Sign.pos => Nat | Sign.neg => Int :=
  match s with
  | Sign.pos => (3 : Nat)
  | Sign.neg => (-3 : Int)
```

Because types are first class and can be computed using the ordinary rules of the Lean language, they can be computed by pattern-matching against a datatype. When Lean is checking this function, it uses the fact that the `match`-expression in the function's body corresponds to the `match`-expression in the type to make `Nat` be the expected type for the `pos` case and to make `Int` be the expected type for the `neg` case.

Applying `posOrNegThree` to `pos` results in the argument name `s` in both the body of the function and its return type being replaced by `pos`. Evaluation can occur both in the expression and its type:

```lean
(posOrNegThree Sign.pos :
 match Sign.pos with | Sign.pos => Nat | Sign.neg => Int)


((match Sign.pos with
  | Sign.pos => (3 : Nat)
  | Sign.neg => (-3 : Int)) :
 match Sign.pos with | Sign.pos => Nat | Sign.neg => Int)


((3 : Nat) : Nat)


3
```

### Linked Lists {#linked-lists}

Lean's standard library includes a canonical linked list datatype, called `List`, and special syntax that makes it more convenient to use. Lists are written in square brackets. For instance, a list that contains the prime numbers less than 10 can be written:

```lean
def primesUnder10 : List Nat := [2, 3, 5, 7]
```

Behind the scenes, `List` is an inductive datatype, defined like this:

```lean
inductive List (α : Type) where
  | nil : List α
  | cons : α → List α → List α
```

The actual definition in the standard library is slightly different, because it uses features that have not yet been presented, but it is substantially similar. This definition says that `List` takes a single type as its argument, just as `PPoint` did. This type is the type of the entries stored in the list. According to the constructors, a `List α` can be built with either `nil` or `cons`. The constructor `nil` represents empty lists and the constructor `cons` is used for non-empty lists. The first argument to `cons` is the head of the list, and the second argument is its tail. A list that contains \\(n\\) entries contains \\(n\\) `cons` constructors, the last of which has `nil` as its tail.

The `primesUnder10` example can be written more explicitly by using `List`'s constructors directly:

```lean
def explicitPrimesUnder10 : List Nat :=
  List.cons 2 (List.cons 3 (List.cons 5 (List.cons 7 List.nil)))
```

These two definitions are completely equivalent, but `primesUnder10` is much easier to read than `explicitPrimesUnder10`.

Functions that consume `List`s can be defined in much the same way as functions that consume `Nat`s. Indeed, one way to think of a linked list is as a `Nat` that has an extra data field dangling off each `succ` constructor. From this point of view, computing the length of a list is the process of replacing each `cons` with a `succ` and the final `nil` with a `zero`. Just as `replaceX` took the type of the fields of the point as an argument, `length` takes the type of the list's entries. For example, if the list contains strings, then the first argument is `String`: `length String ["Sourdough", "bread"]`. It should compute like this:

```lean
length String ["Sourdough", "bread"]


length String (List.cons "Sourdough" (List.cons "bread" List.nil))


Nat.succ (length String (List.cons "bread" List.nil))


Nat.succ (Nat.succ (length String List.nil))


Nat.succ (Nat.succ Nat.zero)


2
```

The definition of `length` is both polymorphic (because it takes the list entry type as an argument) and recursive (because it refers to itself). Generally, functions follow the shape of the data: recursive datatypes lead to recursive functions, and polymorphic datatypes lead to polymorphic functions.

```lean
def length (α : Type) (xs : List α) : Nat :=
  match xs with
  | List.nil => Nat.zero
  | List.cons y ys => Nat.succ (length α ys)
```

Names such as `xs` and `ys` are conventionally used to stand for lists of unknown values. The `s` in the name indicates that they are plural, so they are pronounced “exes” and “whys” rather than “x s” and “y s”.

To make it easier to read functions on lists, the bracket notation `[]` can be used to pattern-match against `nil`, and an infix `::` can be used in place of `cons`:

```lean
def length (α : Type) (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length α ys)
```

### Implicit Arguments {#implicit-parameters}

Both `replaceX` and `length` are somewhat bureaucratic to use, because the type argument is typically uniquely determined by the later values. Indeed, in most languages, the compiler is perfectly capable of determining type arguments on its own, and only occasionally needs help from users. This is also the case in Lean. Arguments can be declared *implicit* by wrapping them in curly braces instead of parentheses when defining a function. For example, a version of `replaceX` with an implicit type argument looks like this:

```lean
def replaceX {α : Type} (point : PPoint α) (newX : α) : PPoint α :=
  { point with x := newX }
```

It can be used with `natOrigin` without providing `Nat` explicitly, because Lean can *infer* the value of `α` from the later arguments:

```lean
#eval replaceX natOrigin 5
```

> **Output**
>
> ```text
> { x := 5, y := 0 }
> ```

Similarly, `length` can be redefined to take the entry type implicitly:

```lean
def length {α : Type} (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

This `length` function can be applied directly to `primesUnder10`:

```lean
#eval length primesUnder10
```

> **Output**
>
> ```text
> 4
> ```

In the standard library, Lean calls this function `List.length`, which means that the dot syntax that is used for structure field access can also be used to find the length of a list:

```lean
#eval primesUnder10.length
```

> **Output**
>
> ```text
> 4
> ```

Just as C# and Java require type arguments to be provided explicitly from time to time, Lean is not always capable of finding implicit arguments. In these cases, they can be provided using their names. For example, a version of `List.length` that only works for lists of integers can be specified by setting `α` to `Int`:

```lean
#check List.length (α := Int)
```

> **Output**
>
> ```text
> List.length : List Int → Nat
> ```

### More Built-In Datatypes {#more-built-in-types}

In addition to lists, Lean's standard library contains a number of other structures and inductive datatypes that can be used in a variety of contexts.

#### `Option` {#Option}

Not every list has a first entry—some lists are empty. Many operations on collections may fail to find what they are looking for. For instance, a function that finds the first entry in a list may not find any such entry. It must therefore have a way to signal that there was no first entry.

Many languages have a `null` value that represents the absence of a value. Instead of equipping existing types with a special `null` value, Lean provides a datatype called `Option` that equips some other type with an indicator for missing values. For instance, a nullable `Int` is represented by `Option Int`, and a nullable list of strings is represented by the type `Option (List String)`. Introducing a new type to represent nullability means that the type system ensures that checks for `null` cannot be forgotten, because an `Option Int` can't be used in a context where an `Int` is expected.

`Option` has two constructors, called `some` and `none`, that respectively represent the non-null and null versions of the underlying type. The non-null constructor, `some`, contains the underlying value, while `none` takes no arguments:

```lean
inductive Option (α : Type) : Type where
  | none : Option α
  | some (val : α) : Option α
```

The `Option` type is very similar to nullable types in languages like C# and Kotlin, but it is not identical. In these languages, if a type (say, `Boolean`) always refers to actual values of the type (`true` and `false`), the type `Boolean?` or `Nullable<Boolean>` additionally admits the `null` value. Tracking this in the type system is very useful: the type checker and other tooling can help programmers remember to check for `null`, and APIs that explicitly describe nullability through type signatures are more informative than ones that don't. However, these nullable types differ from Lean's `Option` in one very important way, which is that they don't allow multiple layers of optionality. `Option (Option Int)` can be constructed with `none`, `some none`, or `some (some 360)`. Kotlin, on the other hand, treats `T??` as being equivalent to `T?`. This subtle difference is rarely relevant in practice, but it can matter from time to time.

To find the first entry in a list, if it exists, use `List.head?`. The question mark is part of the name, and is not related to the use of question marks to indicate nullable types in C# or Kotlin. In the definition of `List.head?`, an underscore is used to represent the tail of the list. In patterns, underscores match anything at all, but do not introduce variables to refer to the matched data. Using underscores instead of names is a way to clearly communicate to readers that part of the input is ignored.

```lean
def List.head? {α : Type} (xs : List α) : Option α :=
  match xs with
  | [] => none
  | y :: _ => some y
```

A Lean naming convention is to define operations that might fail in groups using the suffixes `?` for a version that returns an `Option`, `!` for a version that crashes when provided with invalid input, and `D` for a version that returns a default value when the operation would otherwise fail. Following this pattern, `List.head` requires the caller to provide mathematical evidence that the list is not empty, `List.head?` returns an `Option`, `List.head!` crashes the program when passed an empty list, and `List.headD` takes a default value to return in case the list is empty. The question mark and exclamation mark are part of the name, not special syntax, as Lean's naming rules are more liberal than many languages.

Because `head?` is defined in the `List` namespace, it can be used with accessor notation:

```lean
#eval primesUnder10.head?
```

> **Output**
>
> ```text
> some 2
> ```

However, attempting to test it on the empty list leads to two errors:

```lean
#eval [].head?
```

> **Lean Error**
>
> ```text
> don't know how to synthesize implicit argument `α`
>   @List.nil ?m.3
> context:
> ⊢ Type ?u.3
> ```

> **Lean Error**
>
> ```text
> don't know how to synthesize implicit argument `α`
>   @_root_.List.head? ?m.3 []
> context:
> ⊢ Type ?u.3
> ```

This is because Lean was unable to fully determine the expression's type. In particular, it could neither find the implicit type argument to `List.head?`, nor the implicit type argument to `List.nil`. In Lean's output, `?m.XYZ` represents a part of a program that could not be inferred. These unknown parts are called *metavariables*, and they occur in some error messages. In order to evaluate an expression, Lean needs to be able to find its type, and the type was unavailable because the empty list does not have any entries from which the type can be found. Explicitly providing a type allows Lean to proceed:

```lean
#eval [].head? (α := Int)
```

> **Output**
>
> ```text
> none
> ```

The type can also be provided with a type annotation:

```lean
#eval ([] : List Int).head?
```

> **Output**
>
> ```text
> none
> ```

The error messages provide a useful clue. Both messages use the *same* metavariable to describe the missing implicit argument, which means that Lean has determined that the two missing pieces will share a solution, even though it was unable to determine the actual value of the solution.

#### `Prod` {#prod}

The `Prod` structure, short for “Product”, is a generic way of joining two values together. For instance, a `Prod Nat String` contains a `Nat` and a `String`. In other words, `PPoint Nat` could be replaced by `Prod Nat Nat`. `Prod` is very much like C#'s tuples, the `Pair` and `Triple` types in Kotlin, and `tuple` in C++. Many applications are best served by defining their own structures, even for simple cases like `Point`, because using domain terminology can make it easier to read the code. Additionally, defining structure types helps catch more errors by assigning different types to different domain concepts, preventing them from being mixed up.

On the other hand, there are some cases where it is not worth the overhead of defining a new type. Additionally, some libraries are sufficiently generic that there is no more specific concept than “pair”. Finally, the standard library contains a variety of convenience functions that make it easier to work with the built-in pair type.

The structure `Prod` is defined with two type arguments:

```lean
structure Prod (α : Type) (β : Type) : Type where
  fst : α
  snd : β
```

Lists are used so frequently that there is special syntax to make them more readable. For the same reason, both the product type and its constructor have special syntax. The type `Prod α β` is typically written `α × β`, mirroring the usual notation for a Cartesian product of sets. Similarly, the usual mathematical notation for pairs is available for `Prod`. In other words, instead of writing:

```lean
def fives : String × Int := { fst := "five", snd := 5 }
```

it suffices to write:

```lean
def fives : String × Int := ("five", 5)
```

Both notations are right-associative. This means that the following definitions are equivalent:

```lean
def sevens : String × Int × Nat := ("VII", 7, 4 + 3)
```

```lean
def sevens : String × (Int × Nat) := ("VII", (7, 4 + 3))
```

In other words, all products of more than two types, and their corresponding constructors, are actually nested products and nested pairs behind the scenes.

#### `Sum` {#Sum}

The `Sum` datatype is a generic way of allowing a choice between values of two different types. For instance, a `Sum String Int` is either a `String` or an `Int`. Like `Prod`, `Sum` should be used either when writing very generic code, for a very small section of code where there is no sensible domain-specific type, or when the standard library contains useful functions. In most situations, it is more readable and maintainable to use a custom inductive type.

Values of type `Sum α β` are either the constructor `inl` applied to a value of type `α` or the constructor `inr` applied to a value of type `β`:

```lean
inductive Sum (α : Type) (β : Type) : Type where
  | inl : α → Sum α β
  | inr : β → Sum α β
```

These names are abbreviations for “left injection” and “right injection”, respectively. Just as the Cartesian product notation is used for `Prod`, a “circled plus” notation is used for `Sum`, so `α ⊕ β` is another way to write `Sum α β`. There is no special syntax for `Sum.inl` and `Sum.inr`.

As an example, if pet names can either be dog names or cat names, then a type for them can be introduced as a sum of strings:

```lean
def PetName : Type := String ⊕ String
```

In a real program, it would usually be better to define a custom inductive datatype for this purpose with informative constructor names. Here, `Sum.inl` is to be used for dog names, and `Sum.inr` is to be used for cat names. These constructors can be used to write a list of animal names:

```lean
def animals : List PetName :=
  [Sum.inl "Spot", Sum.inr "Tiger", Sum.inl "Fifi",
   Sum.inl "Rex", Sum.inr "Floof"]
```

Pattern matching can be used to distinguish between the two constructors. For instance, a function that counts the number of dogs in a list of animal names (that is, the number of `Sum.inl` constructors) looks like this:

```lean
def howManyDogs (pets : List PetName) : Nat :=
  match pets with
  | [] => 0
  | Sum.inl _ :: morePets => howManyDogs morePets + 1
  | Sum.inr _ :: morePets => howManyDogs morePets
```

Function calls are evaluated before infix operators, so `howManyDogs morePets + 1` is the same as `(howManyDogs morePets) + 1`. As expected, `#eval howManyDogs animals` yields `3`.

#### `Unit` {#Unit}

`Unit` is a type with just one argumentless constructor, called `unit`. In other words, it describes only a single value, which consists of said constructor applied to no arguments whatsoever. `Unit` is defined as follows:

```lean
inductive Unit : Type where
  | unit : Unit
```

On its own, `Unit` is not particularly useful. However, in polymorphic code, it can be used as a placeholder for data that is missing. For instance, the following inductive datatype represents arithmetic expressions:

```lean
inductive ArithExpr (ann : Type) : Type where
  | int : ann → Int → ArithExpr ann
  | plus : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
  | minus : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
  | times : ann → ArithExpr ann → ArithExpr ann → ArithExpr ann
```

The type argument `ann` stands for annotations, and each constructor is annotated. Expressions coming from a parser might be annotated with source locations, so a return type of `ArithExpr SourcePos` ensures that the parser put a `SourcePos` at each subexpression. Expressions that don't come from the parser, however, will not have source locations, so their type can be `ArithExpr Unit`.

Additionally, because all Lean functions have arguments, zero-argument functions in other languages can be represented as functions that take a `Unit` argument. In a return position, the `Unit` type is similar to `void` in languages derived from C. In the C family, a function that returns `void` will return control to its caller, but it will not return any interesting value. By being an intentionally uninteresting value, `Unit` allows this to be expressed without requiring a special-purpose `void` feature in the type system. Unit's constructor can be written as empty parentheses: `() : Unit`.

#### `Empty` {#Empty}

The `Empty` datatype has no constructors whatsoever. Thus, it indicates unreachable code, because no series of calls can ever terminate with a value at type `Empty`.

`Empty` is not used nearly as often as `Unit`. However, it is useful in some specialized contexts. Many polymorphic datatypes do not use all of their type arguments in all of their constructors. For instance, `Sum.inl` and `Sum.inr` each use only one of `Sum`'s type arguments. Using `Empty` as one of the type arguments to `Sum` can rule out one of the constructors at a particular point in a program. This can allow generic code to be used in contexts that have additional restrictions.

#### Naming: Sums, Products, and Units {#sum-products-units}

Generally speaking, types that offer multiple constructors are called *sum types*, while types whose single constructor takes multiple arguments are called **product types**. These terms are related to sums and products used in ordinary arithmetic. The relationship is easiest to see when the types involved contain a finite number of values. If `α` and `β` are types that contain \\(n\\) and \\(k\\) distinct values, respectively, then `α ⊕ β` contains \\(n + k\\) distinct values and `α × β` contains \\(n \\times k\\) distinct values. For instance, `Bool` has two values: `true` and `false`, and `Unit` has one value: `Unit.unit`. The product `Bool × Unit` has the two values `(true, Unit.unit)` and `(false, Unit.unit)`, and the sum `Bool ⊕ Unit` has the three values `Sum.inl true`, `Sum.inl false`, and `Sum.inr Unit.unit`. Similarly, \\(2 \\times 1 = 2\\), and \\(2 + 1 = 3\\).

### Messages You May Meet {#polymorphism-messages}

Not all definable structures or inductive types can have the type `Type`. In particular, if a constructor takes an arbitrary type as an argument, then the inductive type must have a different type. These errors usually state something about “universe levels”. For example, for this inductive type:

```lean
inductive MyType : Type where
  | ctor : (α : Type) → α → MyType
```

Lean gives the following error:

> **Lean Error**
>
> ```text
> Invalid universe level in constructor `MyType.ctor`: Parameter `α` has type
>   Type
> at universe level
>   2
> which is not less than or equal to the inductive type's resulting universe level
>   1
> ```

A later chapter describes why this is the case, and how to modify definitions to make them work. For now, try making the type an argument to the inductive type as a whole, rather than to the constructor.

Similarly, if a constructor's argument is a function that takes the datatype being defined as an argument, then the definition is rejected. For example:

```lean
inductive MyType : Type where
  | ctor : (MyType → Int) → MyType
```

yields the message:

> **Lean Error**
>
> ```text
> (kernel) arg #1 of 'MyType.ctor' has a non positive occurrence of the datatypes being declared
> ```

For technical reasons, allowing these datatypes could make it possible to undermine Lean's internal logic, making it unsuitable for use as a theorem prover.

Recursive functions that take two parameters should not match against the pair, but rather match each parameter independently. Otherwise, the mechanism in Lean that checks whether recursive calls are made on smaller values is unable to see the connection between the input value and the argument in the recursive call. For example, this function that determines whether two lists have the same length is rejected:

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match (xs, ys) with
  | ([], []) => true
  | (x :: xs', y :: ys') => sameLength xs' ys'
  | _ => false
```

The error message is:

> **Lean Error**
>
> ```text
> fail to show termination for
>   sameLength
> with errors
> failed to infer structural recursion:
> Not considering parameter α of sameLength:
>   it is unchanged in the recursive calls
> Not considering parameter β of sameLength:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     sameLength xs' ys'
> Cannot use parameter ys:
>   failed to eliminate recursive application
>     sameLength xs' ys'
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>               xs ys
> 1) 1816:28-46  ?  ?
> Please use `termination_by` to specify a decreasing measure.
> ```

The problem can be fixed through nested pattern matching:

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match xs with
  | [] =>
    match ys with
    | [] => true
    | _ => false
  | x :: xs' =>
    match ys with
    | y :: ys' => sameLength xs' ys'
    | _ => false
```

[Simultaneous matching](getting-to-know.md#simultaneous-matching), described in the next section, is another way to solve the problem that is often more elegant.

Forgetting an argument to an inductive type can also yield a confusing message. For example, when the argument `α` is not passed to `MyType` in `ctor`'s type:

```lean
inductive MyType (α : Type) : Type where
  | ctor : α → MyType
```

Lean replies with the following error:

> **Lean Error**
>
> ```text
> type expected, got
>   (MyType : Type → Type)
> ```

The error message is saying that `MyType`'s type, which is `Type → Type`, does not itself describe types. `MyType` requires an argument to become an actual honest-to-goodness type.

The same message can appear when type arguments are omitted in other contexts, such as in a type signature for a definition:

```lean
inductive MyType (α : Type) : Type where
  | ctor : α → MyType α
```

```lean
def ofFive : MyType := ctor 5
```

> **Lean Error**
>
> ```text
> type expected, got
>   (MyType : Type → Type)
> ```

Evaluating expressions that use polymorphic types may trigger a situation in which Lean is incapable of displaying a value. The `#eval` command evaluates the provided expression, using the expression's type to determine how to display the result. For some types, such as functions, this process fails, but Lean is perfectly capable of automatically generating display code for most other types. There is no need, for example, to provide Lean with any specific display code for `WoodSplittingTool`:

```lean
inductive WoodSplittingTool where
  | axe
  | maul
  | froe
```

```lean
#eval WoodSplittingTool.axe
```

> **Output**
>
> ```text
> WoodSplittingTool.axe
> ```

There are limits to the automation that Lean uses here, however. `allTools` is a list of all three tools:

```lean
def allTools : List WoodSplittingTool := [
  WoodSplittingTool.axe,
  WoodSplittingTool.maul,
  WoodSplittingTool.froe
]
```

Evaluating it leads to an error:

```lean
#eval allTools
```

> **Lean Error**
>
> ```text
> Could not synthesize a `ToExpr`, `Repr`, or `ToString` instance for type
>   List WoodSplittingTool
> ```

This is because Lean attempts to use code from a built-in table to display a list, but this code demands that display code for `WoodSplittingTool` already exists. This error can be worked around by instructing Lean to generate this display code when a datatype is defined, instead of at the last moment as part of `#eval`, by adding `deriving Repr` to its definition:

```lean
inductive Firewood where
  | birch
  | pine
  | beech
deriving Repr
```

Evaluating a list of `Firewood` succeeds:

```lean
def allFirewood : List Firewood := [
  Firewood.birch,
  Firewood.pine,
  Firewood.beech
]
```

```lean
#eval allFirewood
```

> **Output**
>
> ```text
> [Firewood.birch, Firewood.pine, Firewood.beech]
> ```

### Exercises {#polymorphism-exercises}

- Write a function to find the last entry in a list. It should return an `Option`.
- Write a function that finds the first entry in a list that satisfies a given predicate. Start the definition with `def List.findFirst? {α : Type} (xs : List α) (predicate : α → Bool) : Option α := …`.
- Write a function `Prod.switch` that switches the two fields in a pair for each other. Start the definition with `def Prod.switch {α β : Type} (pair : α × β) : β × α := …`.
- Rewrite the `PetName` example to use a custom datatype and compare it to the version that uses `Sum`.
- Write a function `zip` that combines two lists into a list of pairs. The resulting list should be as long as the shortest input list. Start the definition with `def zip {α β : Type} (xs : List α) (ys : List β) : List (α × β) := …`.
- Write a polymorphic function `take` that returns the first \\(n\\) entries in a list, where \\(n\\) is a `Nat`. If the list contains fewer than \\(n\\) entries, then the resulting list should be the entire input list. `#eval take 3 ["bolete", "oyster"]` should yield `["bolete", "oyster"]`, and `#eval take 1 ["bolete", "oyster"]` should yield `["bolete"]`.
- Using the analogy between types and arithmetic, write a function that distributes products over sums. In other words, it should have type `α × (β ⊕ γ) → (α × β) ⊕ (α × γ)`.
- Using the analogy between types and arithmetic, write a function that turns multiplication by two into a sum. In other words, it should have type `Bool × α → α ⊕ α`.

## Characters, Strings, and Slices {#chars-strings-slices}

In Lean, strings contain Unicode text. Specifically, they are sequences of characters, and characters are Unicode code points. Strings are written in double quotes, and individual characters are written in single quotes. The type of strings is `String` and the type of characters is `Char`.

Strings can be appended with the `++` operator:

```lean
#eval "Hello, " ++ "world"
```

> **Output**
>
> ```text
> "Hello, world"
> ```

A character can be added to the end of a string using `String.push`:

```lean
#eval String.push "Hello" '!'
```

> **Output**
>
> ```text
> "Hello!"
> ```

This function can also be called using the [dot notation](getting-to-know.md#behind-the-scenes) that is used with structure accessors:

```lean
#eval "Hello".push '!'
```

> **Output**
>
> ```text
> "Hello!"
> ```

### Slices {#string-slices}

Strings are represented by their UTF-8 encoding as an array of bytes paired with a cached character count. This means that removing even a single character from a string can result in copying the remaining characters to a new string.

To allow string-processing code to be written from small, composable pieces, many string operations return **string slices**, which are regions of some other string. String slices have the type `String.Slice`. A slice contains a reference to a string along with the start and end positions of the slice, and multiple slices can share the same string. Operations such as dropping prefixes of strings return slices rather than allocating new strings, and large parts of the string API are also implemented for slices.

Operations that return slices include `String.trimAscii`, which returns a slice that drops leading and trailing space, tab, newline, and carriage return characters from a string; `String.drop` and `String.dropEnd`, which drop the specified number of characters from the start or end of a string; and `String.dropWhile` and `String.dropEndWhile`, which respectively remove all the characters that match a pattern from the beginning or end of a string. The patterns used to search in strings are distinct from those used for [pattern matching](getting-to-know.md#pattern-matching); in the string API, they are function arguments that specify characters or specific substrings to match. The string slice API includes all the slice-producing string functions as well, which makes it possible to write string manipulations as a series of incremental steps without risking intermediate string copying.

This code removes characters from the beginning and end of a string without allocating an intermediate string:

```lean
#eval (("small tortoiseshell".drop 6).dropEnd 5).copy
```

> **Output**
>
> ```text
> "tortoise"
> ```

The function `String.Slice.copy` returns a copy of the region of the underlying string that the slice indicates. The initial call to `String.drop` returns a slice, and the call to `String.Slice.dropEnd` returns an adjusted slice. The final call to `copy` creates a string once more.

Unlike strings, slices do not cache a character count. Because the UTF-8 encoding of characters may occupy multiple bytes, there's no efficient way to check the length of a string slice. However, checking whether it is empty can be accomplished with `String.Slice.isEmpty`.

### Matching {#string-matching}

Functions that match parts of strings, such as `String.dropWhile` and `String.dropEndWhile`, are overloaded. They can be called with a variety of different *patterns*, each of which matches substrings in its own way.

The pattern can be a character, in which case runs of the character are removed:

```lean
#eval "red admiral".dropEndWhile 'l'
```

> **Output**
>
> ```text
> red admira
> ```

The output is not in quotes because it is a string slice, and string slices are displayed without surrounding quotes. The pattern may also be a string, in which case runs of the complete string are removed:

```lean
#eval "the the butterfly".dropWhile "the "
```

> **Output**
>
> ```text
> butterfly
> ```

Incomplete matches are not removed:

```lean
#eval ("a gray grayling".drop 2).dropWhile "gray "
```

> **Output**
>
> ```text
> grayling
> ```

The pattern may also be a function that returns `true` or `false`. Characters are removed until the function returns `false`. The slice is converted to a string in order to illustrate that the trailing space remains:

```lean
#eval ("red admiral".dropEndWhile Char.isAlpha).copy
```

> **Output**
>
> ```text
> "red "
> ```

### Messages You May Meet {#string-messages-you-may-meet}

The overloaded string-matching functions are implemented using features that are explained later in the book, namely [type classes](type-classes.md#type-classes) and [dependent types](dependent-types.md#dependent-types). There are two error messages in particular that are useful to learn to read before learning about those features of Lean.

Calling the functions without a pattern results in an error:

```lean
#eval "red admiral".dropEndWhile
```

> **Lean Error**
>
> ```text
> don't know how to synthesize implicit argument `ρ`
>   @String.dropEndWhile ?m.2 "red admiral"
> context:
> ⊢ Type
> ```

This error is stating that Lean can't determine which pattern type to use, because no pattern was provided. It can be fixed by providing a pattern.

When the functions are called with an argument that isn't a valid pattern, there is a compile-time error:

```lean
#eval "12345abcde".dropEndWhile [12]
```

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   String.Slice.Pattern.BackwardPattern [12]
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

This error message means that `String.dropEndWhile` is not overloaded for the pattern `[12]`. It can be fixed by providing a meaningful pattern, such as a function, character, or string.

## Additional Conveniences {#getting-to-know-conveniences}

Lean contains a number of convenience features that make programs much more concise.

### Automatic Implicit Parameters {#automatic-implicit-parameters}

When writing polymorphic functions in Lean, it is typically not necessary to list all the implicit parameters. Instead, they can simply be mentioned. If Lean can determine their type, then they are automatically inserted as implicit parameters. In other words, the previous definition of `length`:

```lean
def length {α : Type} (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

can be written without `{α : Type}`:

```lean
def length (xs : List α) : Nat :=
  match xs with
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

This can greatly simplify highly polymorphic definitions that take many implicit parameters.

### Pattern-Matching Definitions {#pattern-matching-definitions}

When defining functions with `def`, it is quite common to name an argument and then immediately use it with pattern matching. For instance, in `length`, the argument `xs` is used only in `match`. In these situations, the cases of the `match` expression can be written directly, without naming the argument at all.

The first step is to move the arguments' types to the right of the colon, so the return type is a function type. For instance, the type of `length` is `List α → Nat`. Then, replace the `:=` with each case of the pattern match:

```lean
def length : List α → Nat
  | [] => 0
  | y :: ys => Nat.succ (length ys)
```

This syntax can also be used to define functions that take more than one argument. In this case, their patterns are separated by commas. For instance, `drop` takes a number \\(n\\) and a list, and returns the list after removing the first \\(n\\) entries.

```lean
def drop : Nat → List α → List α
  | Nat.zero, xs => xs
  | _, [] => []
  | Nat.succ n, x :: xs => drop n xs
```

Named arguments and patterns can also be used in the same definition. For instance, a function that takes a default value and an optional value, and returns the default when the optional value is `none`, can be written:

```lean
def fromOption (default : α) : Option α → α
  | none => default
  | some x => x
```

This function is called `Option.getD` in the standard library, and can be called with dot notation:

```lean
#eval (some "salmonberry").getD ""
```

> **Output**
>
> ```text
> "salmonberry"
> ```

```lean
#eval none.getD ""
```

> **Output**
>
> ```text
> ""
> ```

### Local Definitions {#local-definitions}

It is often useful to name intermediate steps in a computation. In many cases, intermediate values represent useful concepts all on their own, and naming them explicitly can make the program easier to read. In other cases, the intermediate value is used more than once. As in most other languages, writing down the same code twice in Lean causes it to be computed twice, while saving the result in a variable leads to the result of the computation being saved and re-used.

For instance, `unzip` is a function that transforms a list of pairs into a pair of lists. When the list of pairs is empty, then the result of `unzip` is a pair of empty lists. When the list of pairs has a pair at its head, then the two fields of the pair are added to the result of unzipping the rest of the list. This definition of `unzip` follows that description exactly:

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    (x :: (unzip xys).fst, y :: (unzip xys).snd)
```

Unfortunately, there is a problem: this code is slower than it needs to be. Each entry in the list of pairs leads to two recursive calls, which makes this function take exponential time. However, both recursive calls will have the same result, so there is no reason to make the recursive call twice.

In Lean, the result of the recursive call can be named, and thus saved, using `let`. Local definitions with `let` resemble top-level definitions with `def`: it takes a name to be locally defined, arguments if desired, a type signature, and then a body following `:=`. After the local definition, the expression in which the local definition is available (called the *body* of the `let`-expression) must be on a new line, starting at a column in the file that is less than or equal to that of the `let` keyword. A local definition with `let` in `unzip` looks like this:

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped : List α × List β := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

To use `let` on a single line, separate the local definition from the body with a semicolon.

Local definitions with `let` may also use pattern matching when one pattern is enough to match all cases of a datatype. In the case of `unzip`, the result of the recursive call is a pair. Because pairs have only a single constructor, the name `unzipped` can be replaced with a pair pattern:

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let (xs, ys) : List α × List β := unzip xys
    (x :: xs, y :: ys)
```

Judicious use of patterns with `let` can make code easier to read, compared to writing the accessor calls by hand.

The biggest difference between `let` and `def` is that recursive `let` definitions must be explicitly indicated by writing `let rec`. For instance, one way to reverse a list involves a recursive helper function, as in this definition:

```lean
def reverse (xs : List α) : List α :=
  let rec helper : List α → List α → List α
    | [], soFar => soFar
    | y :: ys, soFar => helper ys (y :: soFar)
  helper xs []
```

The helper function walks down the input list, moving one entry at a time over to `soFar`. When it reaches the end of the input list, `soFar` contains a reversed version of the input.

### Type Inference {#type-inference}

In many situations, Lean can automatically determine an expression's type. In these cases, explicit types may be omitted from both top-level definitions (with `def`) and local definitions (with `let`). For example, the recursive call to `unzip` does not need an annotation:

```lean
def unzip : List (α × β) → List α × List β
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

As a rule of thumb, omitting the types of literal values (like strings and numbers) usually works, although Lean may pick a type for literal numbers that is more specific than the intended type. Lean can usually determine a type for a function application, because it already knows the argument types and the return type. Omitting return types for function definitions will often work, but function parameters typically require annotations. Definitions that are not functions, like `unzipped` in the example, do not need type annotations if their bodies do not need type annotations, and the body of this definition is a function application.

Omitting the return type for `unzip` is possible when using an explicit `match` expression:

```lean
def unzip (pairs : List (α × β)) :=
  match pairs with
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

Generally speaking, it is a good idea to err on the side of too many, rather than too few, type annotations. First off, explicit types communicate assumptions about the code to readers. Even if Lean can determine the type on its own, it can still be easier to read code without having to repeatedly query Lean for type information. Secondly, explicit types help localize errors. The more explicit a program is about its types, the more informative the error messages can be. This is especially important in a language like Lean that has a very expressive type system. Thirdly, explicit types make it easier to write the program in the first place. The type is a specification, and the compiler's feedback can be a helpful tool in writing a program that meets the specification. Finally, Lean's type inference is a best-effort system. Because Lean's type system is so expressive, there is no “best” or most general type to find for all expressions. This means that even if you get a type, there's no guarantee that it's the *right* type for a given application. For instance, `14` can be a `Nat` or an `Int`:

```lean
#check 14
```

> **Output**
>
> ```text
> 14 : Nat
> ```

```lean
#check (14 : Int)
```

> **Output**
>
> ```text
> 14 : Int
> ```

Missing type annotations can give confusing error messages. Omitting all types from the definition of `unzip`:

```lean
def unzip pairs :=
  match pairs with
  | [] => ([], [])
  | (x, y) :: xys =>
    let unzipped := unzip xys
    (x :: unzipped.fst, y :: unzipped.snd)
```

leads to a message about the `match` expression:

> **Lean Error**
>
> ```text
> Invalid match expression: This pattern contains metavariables:
>   []
> ```

This is because `match` needs to know the type of the value being inspected, but that type was not available. A “metavariable” is an unknown part of a program, written `?m.XYZ` in error messages—they are described in the [section on Polymorphism](getting-to-know.md#polymorphism). In this program, the type annotation on the argument is required.

Even some very simple programs require type annotations. For instance, the identity function just returns whatever argument it is passed. With argument and type annotations, it looks like this:

```lean
def id (x : α) : α := x
```

Lean is capable of determining the return type on its own:

```lean
def id (x : α) := x
```

Omitting the argument type, however, causes an error:

```lean
def id x := x
```

> **Lean Error**
>
> ```text
> Failed to infer type of binder `x`
> ```

In general, messages that say something like “failed to infer” or that mention metavariables are often a sign that more type annotations are necessary. Especially while still learning Lean, it is useful to provide most types explicitly.

### Simultaneous Matching {#simultaneous-matching}

Pattern-matching expressions, just like pattern-matching definitions, can match on multiple values at once. Both the expressions to be inspected and the patterns that they match against are written with commas between them, similarly to the syntax used for definitions. Here is a version of `drop` that uses simultaneous matching:

```lean
def drop (n : Nat) (xs : List α) : List α :=
  match n, xs with
  | Nat.zero, ys => ys
  | _, [] => []
  | Nat.succ n , y :: ys => drop n ys
```

Simultaneous matching resembles matching on a pair, but there is an important difference. Lean tracks the connection between the expression being matched and the patterns, and this information is used for purposes that include checking for termination and propagating static type information. As a result, the version of `sameLength` that matches a pair is rejected by the termination checker, because the connection between `xs` and `x :: xs'` is obscured by the intervening pair:

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match (xs, ys) with
  | ([], []) => true
  | (x :: xs', y :: ys') => sameLength xs' ys'
  | _ => false
```

> **Lean Error**
>
> ```text
> fail to show termination for
>   sameLength
> with errors
> failed to infer structural recursion:
> Not considering parameter α of sameLength:
>   it is unchanged in the recursive calls
> Not considering parameter β of sameLength:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     sameLength xs' ys'
> Cannot use parameter ys:
>   failed to eliminate recursive application
>     sameLength xs' ys'
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>               xs ys
> 1) 1816:28-46  ?  ?
> Please use `termination_by` to specify a decreasing measure.
> ```

Simultaneously matching both lists is accepted:

```lean
def sameLength (xs : List α) (ys : List β) : Bool :=
  match xs, ys with
  | [], [] => true
  | x :: xs', y :: ys' => sameLength xs' ys'
  | _, _ => false
```

### Natural Number Patterns {#natural-number-patterns}

In the section on [datatypes and patterns](getting-to-know.md#datatypes-and-patterns), `even` was defined like this:

```lean
def even (n : Nat) : Bool :=
  match n with
  | Nat.zero => true
  | Nat.succ k => not (even k)
```

Just as there is special syntax to make list patterns more readable than using `List.cons` and `List.nil` directly, natural numbers can be matched using literal numbers and `+`. For example, `even` can also be defined like this:

```lean
def even : Nat → Bool
  | 0 => true
  | n + 1 => not (even n)
```

In this notation, the arguments to the `+` pattern serve different roles. Behind the scenes, the left argument (`n` above) becomes an argument to some number of `Nat.succ` patterns, and the right argument (`1` above) determines how many `Nat.succ`s to wrap around the pattern. The explicit patterns in `halve`, which divides a `Nat` by two and drops the remainder:

```lean
def halve : Nat → Nat
  | Nat.zero => 0
  | Nat.succ Nat.zero => 0
  | Nat.succ (Nat.succ n) => halve n + 1
```

can be replaced by numeric literals and `+`:

```lean
def halve : Nat → Nat
  | 0 => 0
  | 1 => 0
  | n + 2 => halve n + 1
```

Behind the scenes, both definitions are completely equivalent. Remember: `halve n + 1` is equivalent to `(halve n) + 1`, not `halve (n + 1)`.

When using this syntax, the second argument to `+` should always be a literal `Nat`. Even though addition is commutative, flipping the arguments in a pattern can result in errors like the following:

```lean
def halve : Nat → Nat
  | 0 => 0
  | 1 => 0
  | 2 + n => halve n + 1
```

> **Lean Error**
>
> ```text
> Invalid pattern(s): `n` is an explicit pattern variable, but it only occurs in positions that are inaccessible to pattern matching:
>   .(Nat.add 2 n)
> ```

This restriction enables Lean to transform all uses of the `+` notation in a pattern into uses of the underlying `Nat.succ`, keeping the language simpler behind the scenes.

### Anonymous Functions {#anonymous-functions}

Functions in Lean need not be defined at the top level. As expressions, functions are produced with the `fun` syntax. Function expressions begin with the keyword `fun`, followed by one or more parameters, which are separated from the return expression using `=>`. For instance, a function that adds one to a number can be written:

```lean
#check fun x => x + 1
```

> **Output**
>
> ```text
> fun x => x + 1 : Nat → Nat
> ```

Type annotations are written the same way as on `def`, using parentheses and colons:

```lean
#check fun (x : Int) => x + 1
```

> **Output**
>
> ```text
> fun x => x + 1 : Int → Int
> ```

Similarly, implicit parameters may be written with curly braces:

```lean
#check fun {α : Type} (x : α) => x
```

> **Output**
>
> ```text
> fun {α} x => x : {α : Type} → α → α
> ```

This style of anonymous function expression is often referred to as a *lambda expression*, because the typical notation used in mathematical descriptions of programming languages uses the Greek letter λ (lambda) where Lean has the keyword `fun`. Even though Lean does permit `λ` to be used instead of `fun`, it is most common to write `fun`.

Anonymous functions also support the multiple-pattern style used in `def`. For instance, a function that returns the predecessor of a natural number if it exists can be written:

```lean
#check fun
  | 0 => none
  | n + 1 => some n
```

> **Output**
>
> ```text
> fun x =>
>   match x with
>   | 0 => none
>   | n.succ => some n : Nat → Option Nat
> ```

Note that Lean's own description of the function has a named argument and a `match` expression. Many of Lean's convenient syntactic shorthands are expanded to simpler syntax behind the scenes, and the abstraction sometimes leaks.

Definitions using `def` that take arguments may be rewritten as function expressions. For instance, a function that doubles its argument can be written as follows:

```lean
def double : Nat → Nat := fun
  | 0 => 0
  | k + 1 => double k + 2
```

When an anonymous function is very simple, like `fun x => x + 1`, the syntax for creating the function can be fairly verbose. In that particular example, six non-whitespace characters are used to introduce the function, and its body consists of only three non-whitespace characters. For these simple cases, Lean provides a shorthand. In an expression surrounded by parentheses, a centered dot character `·` can stand for a parameter, and the expression inside the parentheses becomes the function's body. That particular function can also be written `(· + 1)`.

The centered dot always creates a function out of the *closest* surrounding set of parentheses. For instance, `(· + 5, 3)` is a function that returns a pair of numbers, while `((· + 5), 3)` is a pair of a function and a number. If multiple dots are used, then they become parameters from left to right:

```lean

(1, ·) 2
```

Anonymous functions can be applied in precisely the same way as functions defined using `def` or `let`. The command `#eval (fun x => x + x) 5` results in:

> **Output**
>
> ```text
> 10
> ```

while `#eval (· * 2) 5` results in:

> **Output**
>
> ```text
> 10
> ```

### Namespaces {#namespaces}

Each name in Lean occurs in a *namespace*, which is a collection of names. Names are placed in namespaces using `.`, so `List.map` is the name `map` in the `List` namespace. Names in different namespaces do not conflict with each other, even if they are otherwise identical. This means that `List.map` and `Array.map` are different names. Namespaces may be nested, so `Project.Frontend.User.loginTime` is the name `loginTime` in the nested namespace `Project.Frontend.User`.

Names can be directly defined within a namespace. For instance, the name `double` can be defined in the `Nat` namespace:

```lean
def Nat.double (x : Nat) : Nat := x + x
```

Because `Nat` is also the name of a type, dot notation is available to call `Nat.double` on expressions with type `Nat`:

```lean
#eval (4 : Nat).double
```

> **Output**
>
> ```text
> 8
> ```

In addition to defining names directly in a namespace, a sequence of declarations can be placed in a namespace using the `namespace` and `end` commands. For instance, this defines `triple` and `quadruple` in the namespace `NewNamespace`:

```lean
namespace NewNamespace
def triple (x : Nat) : Nat := 3 * x
def quadruple (x : Nat) : Nat := 2 * x + 2 * x
end NewNamespace
```

To refer to them, prefix their names with `NewNamespace.`:

```lean
#check NewNamespace.triple
```

> **Output**
>
> ```text
> NewNamespace.triple (x : Nat) : Nat
> ```

```lean
#check NewNamespace.quadruple
```

> **Output**
>
> ```text
> NewNamespace.quadruple (x : Nat) : Nat
> ```

Namespaces may be *opened*, which allows the names in them to be used without explicit qualification. Writing `open` `MyNamespace ``in` before an expression causes the contents of `MyNamespace` to be available in the expression. For example, `timesTwelve` uses both `quadruple` and `triple` after opening `NewNamespace`:

```lean
def timesTwelve (x : Nat) :=
  open NewNamespace in
  quadruple (triple x)
```

Namespaces can also be opened prior to a command. This allows all parts of the command to refer to the contents of the namespace, rather than just a single expression. To do this, place the `open`﻿` ... ``in` prior to the command.

```lean
open NewNamespace in
#check quadruple
```

> **Output**
>
> ```text
> NewNamespace.quadruple (x : Nat) : Nat
> ```

Function signatures show the name's full namespace. Namespaces may additionally be opened for *all* following commands for the rest of the file. To do this, simply omit the `in` from a top-level usage of `open`.

### `if let` {#if-let}

When consuming values that have a sum type, it is often the case that only a single constructor is of interest. For example, given this type that represents a subset of Markdown inline elements:

```lean
inductive Inline : Type where
  | lineBreak
  | string : String → Inline
  | emph : Inline → Inline
  | strong : Inline → Inline
```

a function that recognizes string elements and extracts their contents can be written:

```lean
def Inline.string? (inline : Inline) : Option String :=
  match inline with
  | Inline.string s => some s
  | _ => none
```

An alternative way of writing this function's body uses `if` together with `let`:

```lean
def Inline.string? (inline : Inline) : Option String :=
  if let Inline.string s := inline then
    some s
  else none
```

This is very much like the pattern-matching `let` syntax. The difference is that it can be used with sum types, because a fallback is provided in the `else` case. In some contexts, using `if let` instead of `match` can make code easier to read.

### Positional Structure Arguments {#positional-structure-arguments}

The [section on structures](getting-to-know.md#structures) presents two ways of constructing structures:

1. The constructor can be called directly, as in `Point.mk 1 2`.
2. Brace notation can be used, as in `{ x := 1, y := 2 }`.

In some contexts, it can be convenient to pass arguments positionally, rather than by name, but without naming the constructor directly. For instance, defining a variety of similar structure types can help keep domain concepts separate, but the natural way to read the code may treat each of them as being essentially a tuple. In these contexts, the arguments can be enclosed in angle brackets `⟨` and `⟩`. A `Point` can be written `⟨1, 2⟩`. Be careful! Even though they look like the less-than sign `<` and greater-than sign `>`, these brackets are different. They can be input using `\<` and `\>`, respectively.

Just as with the brace notation for named constructor arguments, this positional syntax can only be used in a context where Lean can determine the structure's type, either from a type annotation or from other type information in the program. For instance, `#eval ⟨1, 2⟩` yields the following error:

> **Lean Error**
>
> ```text
> Invalid `⟨...⟩` notation: The expected type of this term could not be determined
> ```

This error occurs because there is no type information available. Adding an annotation, such as in `#eval (⟨1, 2⟩ : Point)`, solves the problem:

> **Output**
>
> ```text
> { x := 1.000000, y := 2.000000 }
> ```

### String Interpolation {#string-interpolation}

In Lean, prefixing a string with `s!` triggers *interpolation*, where expressions contained in curly braces inside the string are replaced with their values. This is similar to `f`-strings in Python and `$`-prefixed strings in C#. For instance,

```lean
#eval s!"three fives is {NewNamespace.triple 5}"
```

yields the output

> **Output**
>
> ```text
> "three fives is 15"
> ```

Not all expressions can be interpolated into a string. For instance, attempting to interpolate a function results in an error.

```lean
#check s!"three fives is {NewNamespace.triple}"
```

yields the error

> **Lean Error**
>
> ```text
> failed to synthesize instance of type class
>   ToString (Nat → Nat)
>
> Hint: Type class instance resolution failures can be inspected with the `set_option trace.Meta.synthInstance true` command.
> ```

This is because there is no standard way to convert functions into strings. Just as the compiler maintains a table that describes how to display the result of evaluating expressions of various types, it maintains a table that describes how to convert values of various types into strings. The message `failed to synthesize instance` means that the Lean compiler didn't find an entry in this table for the given type. The chapter on [type classes](type-classes.md#type-classes) describes this mechanism in more detail, including the means of adding new entries to the table.

## Summary {#getting-to-know-summary}

### Evaluating Expressions {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Evaluating-Expressions}

In Lean, computation occurs when expressions are evaluated. This follows the usual rules of mathematical expressions: sub-expressions are replaced by their values following the usual order of operations, until the entire expression has become a value. When evaluating an `if` or a `match`, the expressions in the branches are not evaluated until the value of the condition or the match subject has been found.

Once they have been given a value, variables never change. Similarly to mathematics but unlike most programming languages, Lean variables are simply placeholders for values, rather than addresses to which new values can be written. Variables' values may come from global definitions with `def`, local definitions with `let`, as named arguments to functions, or from pattern matching.

### Functions {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Functions}

Functions in Lean are first-class values, meaning that they can be passed as arguments to other functions, saved in variables, and used like any other value. Every Lean function takes exactly one argument. To encode a function that takes more than one argument, Lean uses a technique called currying, where providing the first argument returns a function that expects the remaining arguments. To encode a function that takes no arguments, Lean uses the `Unit` type, which is the least informative possible argument.

There are three primary ways of creating functions:

1. Anonymous functions are written using `fun`. For instance, a function that swaps the fields of a `Point` can be written `fun (point : Point) => { x := point.y, y := point.x : Point }`
2. Very simple anonymous functions are written by placing one or more centered dots `·` inside of parentheses. Each centered dot becomes an argument to the function, and the parentheses delimit its body. For instance, a function that subtracts one from its argument can be written as `(· - 1)` instead of as `fun x => x - 1`.
3. Functions can be defined using `def` or `let` by adding an argument list or by using pattern-matching notation.

### Types {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Types}

Lean checks that every expression has a type. Types, such as `Int`, `Point`, `{α : Type} → Nat → α → List α`, and `Option (String ⊕ (Nat × String))`, describe the values that may eventually be found for an expression. Like other languages, types in Lean can express lightweight specifications for programs that are checked by the Lean compiler, obviating the need for certain classes of unit test. Unlike most languages, Lean's types can also express arbitrary mathematics, unifying the worlds of programming and theorem proving. While using Lean for proving theorems is mostly out of scope for this book, *[Theorem Proving in Lean 4](https://leanprover.github.io/theorem_proving_in_lean4/)* contains more information on this topic.

Some expressions can be given multiple types. For instance, `3` can be an `Int` or a `Nat`. In Lean, this should be understood as two separate expressions, one with type `Nat` and one with type `Int`, that happen to be written in the same way, rather than as two different types for the same thing.

Lean is sometimes able to determine types automatically, but types must often be provided by the user. This is because Lean's type system is so expressive. Even when Lean can find a type, it may not find the desired type—`3` could be intended to be used as an `Int`, but Lean will give it the type `Nat` if there are no further constraints. In general, it is a good idea to write most types explicitly, only letting Lean fill out the very obvious types. This improves Lean's error messages and helps make programmer intent more clear.

Some functions or datatypes take types as arguments. They are called *polymorphic*. Polymorphism allows programs such as one that calculates the length of a list without caring what type the entries in the list have. Because types are first class in Lean, polymorphism does not require any special syntax, so types are passed just like other arguments. Naming an argument in a function type allows later types to mention that name, and when the function is applied to an argument, the type of the resulting term is found by replacing the argument's name with the actual value it was applied to.

### Structures and Inductive Types {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Structures-and-Inductive-Types}

Brand new datatypes can be introduced to Lean using the `structure` or `inductive` features. These new types are not considered to be equivalent to any other type, even if their definitions are otherwise identical. Datatypes have *constructors* that explain the ways in which their values can be constructed, and each constructor takes some number of arguments. Constructors in Lean are not the same as constructors in object-oriented languages: Lean's constructors are inert holders of data, rather than active code that initializes an allocated object.

Typically, `structure` is used to introduce a product type (that is, a type with just one constructor that takes any number of arguments), while `inductive` is used to introduce a sum type (that is, a type with many distinct constructors). Datatypes defined with `structure` are provided with one accessor function for each field. Both structures and inductive datatypes may be consumed with pattern matching, which exposes the values stored inside of constructors using a subset of the syntax used to call said constructors. Pattern matching means that knowing how to create a value implies knowing how to consume it.

### Strings and Slices {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Strings-and-Slices}

Strings are sequences of characters, which are themselves Unicode code points. Their run-time representation consists of an array of bytes in the UTF-8 encoding and a cached character count field. Because Lean is a pure functional language, operations such as trimming whitespace from strings would normally need to copy them. This is avoided by having many functions on strings return *string slices*, which pair a reference to a string with starting and ending positions. Slices can be manipulated by updating these starting and ending positions, avoiding copying.

### Recursion {#Functional-Programming-in-Lean--Getting-to-Know-Lean--Summary--Recursion}

A definition is recursive when the name being defined is used in the definition itself. Because Lean is an interactive theorem prover in addition to being a programming language, there are certain restrictions placed on recursive definitions. In Lean's logical side, circular definitions could lead to logical inconsistency.

In order to ensure that recursive definitions do not undermine the logical side of Lean, Lean must be able to prove that all recursive functions terminate, no matter what arguments they are called with. In practice, this means either that recursive calls are all performed on a structurally-smaller piece of the input, which ensures that there is always progress towards a base case, or that users must provide some other evidence that the function always terminates. Similarly, recursive inductive types are not allowed to have a constructor that takes a function *from* the type as an argument, because this would make it possible to encode non-terminating functions.
