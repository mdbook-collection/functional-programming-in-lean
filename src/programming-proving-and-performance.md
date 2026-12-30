# Programming, Proving, and Performance {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance}

This chapter is about programming. Programs need to compute the correct result, but they also need to do so efficiently. To write efficient functional programs, it's important to know both how to use data structures appropriately and how to think about the time and space needed to run a program.

This chapter is also about proofs. One of the most important data structures for efficient programming in Lean is the array, but safe use of arrays requires proving that array indices are in bounds. Furthermore, most interesting algorithms on arrays do not follow the pattern of structural recursion—instead, they iterate over the array. While these algorithms terminate, Lean will not necessarily be able to automatically check this. Proofs can be used to demonstrate why a program terminates.

Rewriting programs to make them faster often results in code that is more difficult to understand. Proofs can also show that two programs always compute the same answers, even if they do so with different algorithms or implementation techniques. In this way, the slow, straightforward program can serve as a specification for the fast, complicated version.

Combining proofs and programming allows programs to be both safe and efficient. Proofs allow elision of run-time bounds checks, they render many tests unnecessary, and they provide an extremely high level of confidence in a program without introducing any runtime performance overhead. However, proving theorems about programs can be time consuming and expensive, so other tools are often more economical.

Interactive theorem proving is a deep topic. This chapter provides only a taste, oriented towards the proofs that come up in practice while programming in Lean. Most interesting theorems are not closely related to programming. Please refer to [Next Steps](next-steps.md#next-steps) for a list of resources for learning more. Just as when learning programming, however, there's no substitute for hands-on experience when learning to write proofs—it's time to get started!

## Tail Recursion {#tail-recursion}

While Lean's `do`-notation makes it possible to use traditional loop syntax such as `for` and `while`, these constructs are translated behind the scenes to invocations of recursive functions. In most programming languages, recursive functions have a key disadvantage with respect to loops: loops consume no space on the stack, while recursive functions consume stack space proportional to the number of recursive calls. Stack space is typically limited, and it is often necessary to take algorithms that are naturally expressed as recursive functions and rewrite them as loops paired with an explicit mutable heap-allocated stack.

In functional programming, the opposite is typically true. Programs that are naturally expressed as mutable loops may consume stack space, while rewriting them to recursive functions can cause them to run quickly. This is due to a key aspect of functional programming languages: *tail-call elimination*. A tail call is a call from one function to another that can be compiled to an ordinary jump, replacing the current stack frame rather than pushing a new one, and tail-call elimination is the process of implementing this transformation.

Tail-call elimination is not just merely an optional optimization. Its presence is a fundamental part of being able to write efficient functional code. For it to be useful, it must be reliable. Programmers must be able to reliably identify tail calls, and they must be able to trust that the compiler will eliminate them.

The function `NonTail.sum` adds the contents of a list of `Nat`s:

```lean
def NonTail.sum : List Nat → Nat
  | [] => 0
  | x :: xs => x + sum xs
```

Applying this function to the list `[1, 2, 3]` results in the following sequence of evaluation steps:

```lean
NonTail.sum [1, 2, 3]


1 + (NonTail.sum [2, 3])


1 + (2 + (NonTail.sum [3]))


1 + (2 + (3 + (NonTail.sum [])))


1 + (2 + (3 + 0))


1 + (2 + 3)


1 + 5


6
```

In the evaluation steps, parentheses indicate recursive calls to `NonTail.sum`. In other words, to add the three numbers, the program must first check that the list is non-empty. To add the head of the list (`1`) to the sum of the tail of the list, it is first necessary to compute the sum of the tail of the list:

```lean

1 + (NonTail.sum [2, 3])
```

But to compute the sum of the tail of the list, the program must check whether it is empty. It is not—the tail is itself a list with `2` at its head. The resulting step is waiting for the return of `NonTail.sum [3]`:

```lean

1 + (2 + (NonTail.sum [3]))
```

The whole point of the run-time call stack is to keep track of the values `1`, `2`, and `3` along with the instruction to add them to the result of the recursive call. As recursive calls are completed, control returns to the stack frame that made the call, so each step of addition is performed. Storing the heads of the list and the instructions to add them is not free; it takes space proportional to the length of the list.

The function `Tail.sum` also adds the contents of a list of `Nat`s:

```lean
def Tail.sumHelper (soFar : Nat) : List Nat → Nat
  | [] => soFar
  | x :: xs => sumHelper (x + soFar) xs

def Tail.sum (xs : List Nat) : Nat :=
  Tail.sumHelper 0 xs
```

Applying it to the list `[1, 2, 3]` results in the following sequence of evaluation steps:

```lean
Tail.sum [1, 2, 3]


Tail.sumHelper 0 [1, 2, 3]


Tail.sumHelper (0 + 1) [2, 3]


Tail.sumHelper 1 [2, 3]


Tail.sumHelper (1 + 2) [3]


Tail.sumHelper 3 [3]


Tail.sumHelper (3 + 3) []


Tail.sumHelper 6 []


6
```

The internal helper function calls itself recursively, but it does so in a way where nothing needs to be remembered in order to compute the final result. When `Tail.sumHelper` reaches its base case, control can be returned directly to `Tail.sum`, because the intermediate invocations of `Tail.sumHelper` simply return the results of their recursive calls unmodified. In other words, a single stack frame can be re-used for each recursive invocation of `Tail.sumHelper`. Tail-call elimination is exactly this re-use of the stack frame, and `Tail.sumHelper` is referred to as a *tail-recursive function*.

The first argument to `Tail.sumHelper` contains all of the information that would otherwise need to be tracked in the call stack—namely, the sum of the numbers encountered so far. In each recursive call, this argument is updated with new information, rather than adding new information to the call stack. Arguments like `soFar` that replace the information from the call stack are called *accumulators*.

At the time of writing and on the author's computer, `NonTail.sum` crashes with a stack overflow when passed a list with 216,856 or more entries. `Tail.sum`, on the other hand, can sum a list of 100,000,000 elements without a stack overflow. Because no new stack frames need to be pushed while running `Tail.sum`, it is completely equivalent to a `while` loop with a mutable variable that holds the current list. At each recursive call, the function argument on the stack is simply replaced with the next node of the list.

### Tail and Non-Tail Positions {#tail-positions}

The reason why `Tail.sumHelper` is tail recursive is that the recursive call is in *tail position*. Informally speaking, a function call is in tail position when the caller does not need to modify the returned value in any way, but will just return it directly. More formally, tail position can be defined explicitly for expressions.

If a `match`-expression is in tail position, then each of its branches is also in tail position. Once a `match` has selected a branch, control proceeds immediately to it. Similarly, both branches of an `if`-expression are in tail position if the `if`-expression itself is in tail position. Finally, if a `let`-expression is in tail position, then its body is as well.

All other positions are not in tail position. The arguments to a function or a constructor are not in tail position because evaluation must track the function or constructor that will be applied to the argument's value. The body of an inner function is not in tail position because control may not even pass to it: function bodies are not evaluated until the function is called. Similarly, the body of a function type is not in tail position. To evaluate `E` in `(x : α) → E`, it is necessary to track that the resulting type must have `(x : α) → ...` wrapped around it.

In `NonTail.sum`, the recursive call is not in tail position because it is an argument to `+`. In `Tail.sumHelper`, the recursive call is in tail position because it is immediately underneath a pattern match, which itself is the body of the function.

At the time of writing, Lean only eliminates direct tail calls in recursive functions. This means that tail calls to `f` in `f`'s definition will be eliminated, but not tail calls to some other function `g`. While it is certainly possible to eliminate a tail call to some other function, saving a stack frame, this is not yet implemented in Lean.

### Reversing Lists {#reversing-lists-tail-recursively}

The function `NonTail.reverse` reverses lists by appending the head of each sub-list to the end of the result:

```lean
def NonTail.reverse : List α → List α
  | [] => []
  | x :: xs => reverse xs ++ [x]
```

Using it to reverse `[1, 2, 3]` yields the following sequence of steps:

```lean
NonTail.reverse [1, 2, 3]


(NonTail.reverse [2, 3]) ++ [1]


((NonTail.reverse [3]) ++ [2]) ++ [1]


(((NonTail.reverse []) ++ [3]) ++ [2]) ++ [1]


(([] ++ [3]) ++ [2]) ++ [1]


([3] ++ [2]) ++ [1]


[3, 2] ++ [1]


[3, 2, 1]
```

The tail-recursive version uses `x :: ·` instead of `· ++ [x]` on the accumulator at each step:

```lean
def Tail.reverseHelper (soFar : List α) : List α → List α
  | [] => soFar
  | x :: xs => reverseHelper (x :: soFar) xs

def Tail.reverse (xs : List α) : List α :=
  Tail.reverseHelper [] xs
```

This is because the context saved in each stack frame while computing with `NonTail.reverse` is applied beginning at the base case. Each “remembered” piece of context is executed in last-in, first-out order. On the other hand, the accumulator-passing version modifies the accumulator beginning from the first entry in the list, rather than the original base case, as can be seen in the series of reduction steps:

```lean
Tail.reverse [1, 2, 3]


Tail.reverseHelper [] [1, 2, 3]


Tail.reverseHelper [1] [2, 3]


Tail.reverseHelper [2, 1] [3]


Tail.reverseHelper [3, 2, 1] []


[3, 2, 1]
```

In other words, the non-tail-recursive version starts at the base case, modifying the result of recursion from right to left through the list. The entries in the list affect the accumulator in a first-in, first-out order. The tail-recursive version with the accumulator starts at the head of the list, modifying an initial accumulator value from left to right through the list.

Because addition is commutative, nothing needed to be done to account for this in `Tail.sum`. Appending lists is not commutative, so care must be taken to find an operation that has the same effect when run in the opposite direction. Appending `[x]` after the result of the recursion in `NonTail.reverse` is analogous to adding `x` to the beginning of the list when the result is built in the opposite order.

### Multiple Recursive Calls {#multiple-call-tail-recursion}

In the definition of `BinTree.mirror`, there are two recursive calls:

```lean
def BinTree.mirror : BinTree α → BinTree α
  | .leaf => .leaf
  | .branch l x r => .branch (mirror r) x (mirror l)
```

Just as imperative languages would typically use a while loop for functions like `reverse` and `sum`, they would typically use recursive functions for this kind of traversal. This function cannot be straightforwardly rewritten to be tail recursive using accumulator-passing style, at least not using the techniques presented in this book.

Typically, if more than one recursive call is required for each recursive step, then it will be difficult to use accumulator-passing style. This difficulty is similar to the difficulty of rewriting a recursive function to use a loop and an explicit data structure, with the added complication of convincing Lean that the function terminates. However, as in `BinTree.mirror`, multiple recursive calls often indicate a data structure that has a constructor with multiple recursive occurrences of itself. In these cases, the depth of the structure is often logarithmic with respect to its overall size, which makes the tradeoff between stack and heap less stark. There are systematic techniques for making these functions tail-recursive, such as using *continuation-passing style* and *defunctionalization*, but they are outside the scope of this book.

### Exercises {#tail-recursion-exercises}

Translate each of the following non-tail-recursive functions into accumulator-passing tail-recursive functions:

```lean
def NonTail.length : List α → Nat
  | [] => 0
  | _ :: xs => NonTail.length xs + 1
```

```lean
def NonTail.factorial : Nat → Nat
  | 0 => 1
  | n + 1 => factorial n * (n + 1)
```

The translation of `NonTail.filter` should result in a program that takes constant stack space through tail recursion, and time linear in the length of the input list. A constant factor overhead is acceptable relative to the original:

```lean
def NonTail.filter (p : α → Bool) : List α → List α
  | [] => []
  | x :: xs =>
    if p x then
      x :: filter p xs
    else
      filter p xs
```

## Proving Equivalence {#proving-tail-rec-equiv}

Programs that have been rewritten to use tail recursion and an accumulator can look quite different from the original program. The original recursive function is often much easier to understand, but it runs the risk of exhausting the stack at run time. After testing both versions of the program on examples to rule out simple bugs, proofs can be used to show once and for all that the programs are equivalent.

### Proving `sum` Equal {#proving-sum-equal}

To prove that both versions of `sum` are equal, begin by writing the theorem statement with a stub proof:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  skip
```

As expected, Lean describes an unsolved goal:

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ NonTail.sum = Tail.sum
> ```

The `rfl` tactic cannot be applied here because `NonTail.sum` and `Tail.sum` are not definitionally equal. Functions can be equal in more ways than just definitional equality, however. It is also possible to prove that two functions are equal by proving that they produce equal outputs for the same input. In other words, \\(f = g\\) can be proved by proving that \\(f(x) = g(x)\\) for all possible inputs \\(x\\). This principle is called *function extensionality*. Function extensionality is exactly the reason why `NonTail.sum` equals `Tail.sum`: they both sum lists of numbers.

In Lean's tactic language, function extensionality is invoked using `funext`, followed by a name to be used for the arbitrary argument. The arbitrary argument is added as an assumption to the context, and the goal changes to require a proof that the functions applied to this argument are equal:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sum xs
> ```

This goal can be proved by induction on the argument `xs`. Both `sum` functions return `0` when applied to the empty list, which serves as a base case. Adding a number to the beginning of the input list causes both functions to add that number to the result, which serves as an induction step. Invoking the `induction` tactic results in two goals:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => skip
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> ⊢ NonTail.sum [] = Tail.sum []
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ NonTail.sum (y :: ys) = Tail.sum (y :: ys)
> ```

The base case for `nil` can be solved using `rfl`, because both functions return `0` when passed the empty list:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih => skip
```

The first step in solving the induction step is to simplify the goal, asking `simp` to unfold `NonTail.sum` and `Tail.sum`:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + NonTail.sum ys = Tail.sumHelper 0 (y :: ys)
> ```

Unfolding `Tail.sum` revealed that it immediately delegates to `Tail.sumHelper`, which should also be simplified:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum, Tail.sumHelper]
```

In the resulting goal, `sumHelper` has taken a step of computation and added `y` to the accumulator:

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + NonTail.sum ys = Tail.sumHelper y ys
> ```

Rewriting with the induction hypothesis removes all mentions of `NonTail.sum` from the goal:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [NonTail.sum, Tail.sum, Tail.sumHelper]
    rw [ih]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : NonTail.sum ys = Tail.sum ys
> ⊢ y + Tail.sum ys = Tail.sumHelper y ys
> ```

This new goal states that adding some number to the sum of a list is the same as using that number as the initial accumulator in `sumHelper`. For the sake of clarity, this new goal can be proved as a separate theorem:

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> n : Nat
> ⊢ n + Tail.sum xs = Tail.sumHelper n xs
> ```

Once again, this is a proof by induction where the base case uses `rfl`:

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => rfl
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> n y : Nat
> ys : List Nat
> ih : n + Tail.sum ys = Tail.sumHelper n ys
> ⊢ n + Tail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

Because this is an inductive step, the goal should be simplified until it matches the induction hypothesis `ih`. Simplifying, using the definitions of `Tail.sum` and `Tail.sumHelper`, results in the following:

```lean
theorem helper_add_sum_accum (xs : List Nat) (n : Nat) :
    n + Tail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => rfl
  | cons y ys ih =>
    simp [Tail.sum, Tail.sumHelper]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> n y : Nat
> ys : List Nat
> ih : n + Tail.sum ys = Tail.sumHelper n ys
> ⊢ n + Tail.sumHelper y ys = Tail.sumHelper (y + n) ys
> ```

Ideally, the induction hypothesis could be used to replace `Tail.sumHelper (y + n) ys`, but they don't match. The induction hypothesis can be used for `Tail.sumHelper n ys`, not `Tail.sumHelper (y + n) ys`. In other words, this proof is stuck.

### A Second Attempt {#proving-sum-equal-again}

Rather than attempting to muddle through the proof, it's time to take a step back and think. Why is it that the tail-recursive version of the function is equal to the non-tail-recursive version? Fundamentally speaking, at each entry in the list, the accumulator grows by the same amount as would be added to the result of the recursion. This insight can be used to write an elegant proof. Crucially, the proof by induction must be set up such that the induction hypothesis can be applied to *any* accumulator value.

Discarding the prior attempt, the insight can be encoded as the following statement:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  skip
```

In this statement, it's very important that `n` is part of the type that's after the colon. The resulting goal begins with `∀ (n : Nat)`, which is short for “For all `n`”:

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ ∀ (n : Nat), n + NonTail.sum xs = Tail.sumHelper n xs
> ```

Using the induction tactic results in goals that include this “for all” statement:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => skip
  | cons y ys ih => skip
```

In the `nil` case, the goal is:

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> ⊢ ∀ (n : Nat), n + NonTail.sum [] = Tail.sumHelper n []
> ```

For the induction step for `cons`, both the induction hypothesis and the specific goal contain the “for all `n`”:

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> ⊢ ∀ (n : Nat), n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

In other words, the goal has become more challenging to prove, but the induction hypothesis is correspondingly more useful.

A mathematical proof for a statement that beings with “for all \\(x\\)” should assume some arbitrary \\(x\\), and prove the statement. “Arbitrary” means that no additional properties of \\(x\\) are assumed, so the resulting statement will work for *any* \\(x\\). In Lean, a “for all” statement is a dependent function: no matter which specific value it is applied to, it will return evidence of the proposition. Similarly, the process of picking an arbitrary \\(x\\) is the same as using `fun x => ...`. In the tactic language, this process of selecting an arbitrary \\(x\\) is performed using the `intro` tactic, which produces the function behind the scenes when the tactic script has completed. The `intro` tactic should be provided with the name to be used for this arbitrary value.

Using the `intro` tactic in the `nil` case removes the `∀ (n : Nat),` from the goal, and adds an assumption `n : Nat`:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => intro n
  | cons y ys ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> n : Nat
> ⊢ n + NonTail.sum [] = Tail.sumHelper n []
> ```

Both sides of this propositional equality are definitionally equal to `n`, so `rfl` suffices:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih => skip
```

The `cons` goal also contains a “for all”:

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> ⊢ ∀ (n : Nat), n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

This suggests the use of `intro`.

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + NonTail.sum (y :: ys) = Tail.sumHelper n (y :: ys)
> ```

The proof goal now contains both `NonTail.sum` and `Tail.sumHelper` applied to `y :: ys`. The simplifier can make the next step more clear:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + (y + NonTail.sum ys) = Tail.sumHelper (y + n) ys
> ```

This goal is very close to matching the induction hypothesis. There are two ways in which it does not match:

- The left-hand side of the equation is `n + (y + NonTail.sum ys)`, but the induction hypothesis needs the left-hand side to be a number added to `NonTail.sum ys`. In other words, this goal should be rewritten to `(n + y) + NonTail.sum ys`, which is valid because addition of natural numbers is associative.
- When the left side has been rewritten to `(y + n) + NonTail.sum ys`, the accumulator argument on the right side should be `n + y` rather than `y + n` in order to match. This rewrite is valid because addition is also commutative.

The associativity and commutativity of addition have already been proved in Lean's standard library. The proof of associativity is named `Nat.add_assoc`, and its type is `(n m k : Nat) → (n + m) + k = n + (m + k)`, while the proof of commutativity is called `Nat.add_comm` and has type `(n m : Nat) → n + m = m + n`. Normally, the `rw` tactic is provided with an expression whose type is an equality. However, if the argument is instead a dependent function whose return type is an equality, it attempts to find arguments to the function that would allow the equality to match something in the goal. There is only one opportunity to apply associativity, though the direction of the rewrite must be reversed because the right side of the equality in `(n + m) + k = n + (m + k)` is the one that matches the proof goal:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + y + NonTail.sum ys = Tail.sumHelper (y + n) ys
> ```

Rewriting directly with `rw [Nat.add_comm]`, however, leads to the wrong result. The `rw` tactic guesses the wrong location for the rewrite, leading to an unintended goal:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ NonTail.sum ys + (n + y) = Tail.sumHelper (y + n) ys
> ```

This can be fixed by explicitly providing `y` and `n` as arguments to `Nat.add_comm`:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil =>
    intro n
    rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm y n]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> y : Nat
> ys : List Nat
> ih : ∀ (n : Nat), n + NonTail.sum ys = Tail.sumHelper n ys
> n : Nat
> ⊢ n + y + NonTail.sum ys = Tail.sumHelper (n + y) ys
> ```

The goal now matches the induction hypothesis. In particular, the induction hypothesis's type is a dependent function type. Applying `ih` to `n + y` results in exactly the desired type. The `exact` tactic completes a proof goal if its argument has exactly the desired type:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) :
    (n : Nat) → n + NonTail.sum xs = Tail.sumHelper n xs := by
  induction xs with
  | nil => intro n; rfl
  | cons y ys ih =>
    intro n
    simp [NonTail.sum, Tail.sumHelper]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm y n]
    exact ih (n + y)
```

The actual proof requires only a little additional work to get the goal to match the helper's type. The first step is still to invoke function extensionality:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sum xs
> ```

The next step is unfold `Tail.sum`, exposing `Tail.sumHelper`:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ NonTail.sum xs = Tail.sumHelper 0 xs
> ```

Having done this, the types almost match. However, the helper has an additional addend on the left side. In other words, the proof goal is `NonTail.sum xs = Tail.sumHelper 0 xs`, but applying `non_tail_sum_eq_helper_accum` to `xs` and `0` yields the type `0 + NonTail.sum xs = Tail.sumHelper 0 xs`. Another standard library proof, `Nat.zero_add`, has type `(n : Nat) → 0 + n = n`. Applying this function to `NonTail.sum xs` results in an expression with type `0 + NonTail.sum xs = NonTail.sum xs`, so rewriting from right to left results in the desired goal:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
  rw [←Nat.zero_add (NonTail.sum xs)]
```

> **Lean Error**
>
> ```text
> unsolved goals
> xs : List Nat
> ⊢ 0 + NonTail.sum xs = Tail.sumHelper 0 xs
> ```

Finally, the helper can be used to complete the proof:

```lean
theorem non_tail_sum_eq_tail_sum : NonTail.sum = Tail.sum := by
  funext xs
  simp [Tail.sum]
  rw [←Nat.zero_add (NonTail.sum xs)]
  exact non_tail_sum_eq_helper_accum xs 0
```

This proof demonstrates a general pattern that can be used when proving that an accumulator-passing tail-recursive function is equal to the non-tail-recursive version. The first step is to discover the relationship between the starting accumulator argument and the final result. For instance, beginning `Tail.sumHelper` with an accumulator of `n` results in the final sum being added to `n`, and beginning `Tail.reverseHelper` with an accumulator of `ys` results in the final reversed list being prepended to `ys`. The second step is to write down this relationship as a theorem statement and prove it by induction. While the accumulator is always initialized with some neutral value in practice, such as `0` or `[]`, this more general statement that allows the starting accumulator to be any value is what's needed to get a strong enough induction hypothesis. Finally, using this helper theorem with the actual initial accumulator value results in the desired proof. For example, in `non_tail_sum_eq_tail_sum`, the accumulator is specified to be `0`. This may require rewriting the goal to make the neutral initial accumulator values occur in the right place.

### Functional Induction {#fun-induction}

The proof of `non_tail_sum_eq_helper_accum` follows the implementation of `Tail.sumHelper` closely. There is not, however, a perfect match between the implementation and the structure expected by mathematical induction, which makes it necessary to manage the assumption `n` carefully. This is a small amount of work in the case of `non_tail_sum_eq_helper_accum`, but proofs about functions whose definitions are further from the structure expected by `induction` require more bookkeeping.

In addition to proving theorems about recursive functions by induction on one of the arguments, Lean supports proofs by induction on the recursive call structure of functions. This **functional induction** results in a base case for each branch of the function's control flow that does not include a recursive call, and inductive steps for each branch that does. A proof by functional induction should demonstrate that the theorem holds for the non-recursive branches, and that if the theorem holds for the result of each recursive call, then it also holds for the result of the recursive branch.

Using functional induction simplifies `non_tail_sum_eq_helper_accum`:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper with
  | case1 n => skip
  | case2 n y ys ih => skip
```

Each branch of the proof matches the corresponding branch of `Tail.sumHelper`:

```lean
def Tail.sumHelper (soFar : Nat) : List Nat → Nat
  | [] => soFar
  | x :: xs => sumHelper (x + soFar) xs
```

In the first, `case1`, the right side of the equality is the accumulator value, called `n` in the proof:

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> n : Nat
> ⊢ n + NonTail.sum [] = n
> ```

In the second, `case2`, the right side of the equality is the next step in the tail-recursive loop:

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> n y : Nat
> ys : List Nat
> ih : y + n + NonTail.sum ys = Tail.sumHelper (y + n) ys
> ⊢ n + NonTail.sum (y :: ys) = Tail.sumHelper (y + n) ys
> ```

The resulting proof can be simpler. The fundamentals of the argument, including the properties of addition that are used, are the same; however, the bookkeeping has been removed. It is no longer necessary to manually juggle the accumulator value, and the induction hypothesis can be used directly instead of requiring instantiation:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper with
  | case1 n => simp [NonTail.sum]
  | case2 n y ys ih =>
    simp [NonTail.sum]
    rw [←Nat.add_assoc]
    rw [Nat.add_comm n y]
    assumption
```

The `grind` tactic is very well suited to this kind of goal. Unlike `simp` and `rw`, it is not directional; internally, it accumulates a collection of facts until it either proves the goal completely or fails to do so. It is preconfigured to use basic facts about arithmetic, such as the associativity and commutativity of addition, and it automatically uses local assumptions such as the induction hypothesis. Using `grind`, this proof becomes short and to-the-point:

```lean
theorem non_tail_sum_eq_helper_accum (xs : List Nat) (n : Nat) :
    n + NonTail.sum xs = Tail.sumHelper n xs := by
  fun_induction Tail.sumHelper <;> grind [NonTail.sum]
```

This proof also matches the way the proof might be explained to a skilled programmer: “Just check both branches of `Tail.sumHelper`!”

### Exercise {#tail-recursion-proof-exercises}

#### Warming Up {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Proving-Equivalence--Exercise--Warming-Up}

Write your own proofs for `Nat.zero_add`, `Nat.add_assoc`, and `Nat.add_comm` using the `induction` tactic.

#### More Accumulator Proofs {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Proving-Equivalence--Exercise--More-Accumulator-Proofs}

##### Reversing Lists {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Proving-Equivalence--Exercise--More-Accumulator-Proofs--Reversing-Lists}

Adapt the proof for `sum` into a proof for `NonTail.reverse` and `Tail.reverse`. The first step is to think about the relationship between the accumulator value being passed to `Tail.reverseHelper` and the non-tail-recursive reverse. Just as adding a number to the accumulator in `Tail.sumHelper` is the same as adding it to the overall sum, using `List.cons` to add a new entry to the accumulator in `Tail.reverseHelper` is equivalent to some change to the overall result. Try three or four different accumulator values with pencil and paper until the relationship becomes clear. Use this relationship to prove a suitable helper theorem. Try proving this helper theorem both using induction on lists and via functional induction. Then, write down the overall theorem. Because `NonTail.reverse` and `Tail.reverse` are polymorphic, stating their equality requires the use of `@` to stop Lean from trying to figure out which type to use for `α`. Once `α` is treated as an ordinary argument, `funext` should be invoked with both `α` and `xs`:

```lean
theorem non_tail_reverse_eq_tail_reverse :
    @NonTail.reverse = @Tail.reverse := by
  funext α xs
```

This results in a suitable goal:

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> xs : List α
> ⊢ NonTail.reverse xs = Tail.reverse xs
> ```

##### Factorial {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Proving-Equivalence--Exercise--More-Accumulator-Proofs--Factorial}

Prove that `NonTail.factorial` from the exercises in the previous section is equal to your tail-recursive solution by finding the relationship between the accumulator and the result and proving a suitable helper theorem.

## Arrays and Termination {#array-termination}

To write efficient code, it is important to select appropriate data structures. Linked lists have their place: in some applications, the ability to share the tails of lists is very important. However, most use cases for a variable-length sequential collection of data are better served by arrays, which have both less memory overhead and better locality.

Arrays, however, have two drawbacks relative to lists:

1. Arrays are accessed through indexing, rather than by pattern matching, which imposes [proof obligations](props-proofs-indexing.md#props-proofs-indexing) in order to maintain safety.
2. A loop that processes an entire array from left to right is a tail-recursive function, but it does not have an argument that decreases on each call.

Making effective use of arrays requires knowing how to prove to Lean that an array index is in bounds, and how to prove that an array index that approaches the size of the array also causes the program to terminate. Both of these are expressed using an inequality proposition, rather than propositional equality.

### Inequality {#inequality}

Because different types have different notions of ordering, inequality is governed by two type classes, called `LE` and `LT`. The table in the section on [standard type classes](type-classes.md#equality-and-ordering) describes how these classes relate to the syntax:

- Expression
- Desugaring
- Class Name
- `x < y`
- `LT.lt x y`
- `LT`
- `x ≤ y`
- `LE.le x y`
- `LE`
- `x > y`
- `LT.lt y x`
- `LT`
- `x ≥ y`
- `LE.le y x`
- `LE`

In other words, a type may customize the meaning of the `<` and `≤` operators, while `>` and `≥` derive their meanings from `<` and `≤`. The classes `LT` and `LE` have methods that return propositions rather than `Bool`s:

```lean
class LE (α : Type u) where
  le : α → α → Prop

class LT (α : Type u) where
  lt : α → α → Prop
```

The instance of `LE` for `Nat` delegates to `Nat.le`:

```lean
instance : LE Nat where
  le := Nat.le
```

Defining `Nat.le` requires a feature of Lean that has not yet been presented: it is an inductively-defined relation.

#### Inductively-Defined Propositions, Predicates, and Relations {#inductive-props}

`Nat.le` is an *inductively-defined relation*. Just as `inductive` can be used to create new datatypes, it can be used to create new propositions. When a proposition takes an argument, it is referred to as a *predicate* that may be true for some, but not all, potential arguments. Propositions that take multiple arguments are called *relations*.

Each constructor of an inductively defined proposition is a way to prove it. In other words, the declaration of the proposition describes the different forms of evidence that it is true. A proposition with no arguments that has a single constructor can be quite easy to prove:

```lean
inductive EasyToProve : Prop where
  | heresTheProof : EasyToProve
```

The proof consists of using its constructor:

```lean
theorem fairlyEasy : EasyToProve := by
  constructor
```

In fact, the proposition `True`, which should always be easy to prove, is defined just like `EasyToProve`:

```lean
inductive True : Prop where
  | intro : True
```

Inductively-defined propositions that don't take arguments are not nearly as interesting as inductively-defined datatypes. This is because data is interesting in its own right—the natural number `3` is different from the number `35`, and someone who has ordered 3 pizzas will be upset if 35 arrive at their door 30 minutes later. The constructors of a proposition describe ways in which the proposition can be true, but once a proposition has been proved, there is no need to know *which* underlying constructors were used. This is why most interesting inductively-defined types in the `Prop` universe take arguments.

The inductively-defined predicate `IsThree` states that its argument is three:

```lean
inductive IsThree : Nat → Prop where
  | isThree : IsThree 3
```

The mechanism used here is just like [indexed families such as `HasCol`](dependent-types.md#column-pointers), except the resulting type is a proposition that can be proved rather than data that can be used.

Using this predicate, it is possible to prove that three is indeed three:

```lean
theorem three_is_three : IsThree 3 := by
  constructor
```

Similarly, `IsFive` is a predicate that states that its argument is `5`:

```lean
inductive IsFive : Nat → Prop where
  | isFive : IsFive 5
```

If a number is three, then the result of adding two to it should be five. This can be expressed as a theorem statement:

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  skip
```

The resulting goal has a function type:

> **Lean Error**
>
> ```text
> unsolved goals
> n : Nat
> ⊢ IsThree n → IsFive (n + 2)
> ```

Thus, the `intro` tactic can be used to convert the argument into an assumption:

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
```

> **Lean Error**
>
> ```text
> unsolved goals
> n : Nat
> three : IsThree n
> ⊢ IsFive (n + 2)
> ```

Given the assumption that `n` is three, it should be possible to use the constructor of `IsFive` to complete the proof:

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  constructor
```

However, this results in an error:

> **Lean Error**
>
> ```text
> Tactic `constructor` failed: no applicable constructor found
>
> n : Nat
> three : IsThree n
> ⊢ IsFive (n + 2)
> ```

This error occurs because `n + 2` is not definitionally equal to `5`. In an ordinary function definition, dependent pattern matching on the assumption `three` could be used to refine `n` to `3`. The tactic equivalent of dependent pattern matching is `cases`, which has a syntax similar to that of `induction`:

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  cases three with
  | isThree => skip
```

In the remaining case, `n` has been refined to `3`:

> **Lean Error**
>
> ```text
> unsolved goals
> case isThree
> ⊢ IsFive (3 + 2)
> ```

Because `3 + 2` is definitionally equal to `5`, the constructor is now applicable:

```lean
theorem three_plus_two_five : IsThree n → IsFive (n + 2) := by
  intro three
  cases three with
  | isThree => constructor
```

The standard false proposition `False` has no constructors, making it impossible to provide direct evidence for. The only way to provide evidence for `False` is if an assumption is itself impossible, similarly to how `nomatch` can be used to mark code that the type system can see is unreachable. As described in [the initial Interlude on proofs](props-proofs-indexing.md#connectives), the negation `Not A` is short for `A → False`. `Not A` can also be written `¬A`.

It is not the case that four is three:

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  skip
```

The initial proof goal contains `Not`:

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ ¬IsThree 4
> ```

The fact that it's actually a function type can be exposed using `unfold`:

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  unfold Not
```

> **Lean Error**
>
> ```text
> unsolved goals
> ⊢ IsThree 4 → False
> ```

Because the goal is a function type, `intro` can be used to convert the argument into an assumption. There is no need to keep `unfold`, as `intro` can unfold the definition of `Not` itself:

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  intro h
```

> **Lean Error**
>
> ```text
> unsolved goals
> h : IsThree 4
> ⊢ False
> ```

In this proof, the `cases` tactic solves the goal immediately:

```lean
theorem four_is_not_three : ¬ IsThree 4 := by
  intro h
  cases h
```

Just as a pattern match on a `Vect String 2` doesn't need to include a case for `Vect.nil`, a proof by cases over `IsThree 4` doesn't need to include a case for `isThree`.

#### Inequality of Natural Numbers {#inequality-of-natural-numbers}

The definition of `Nat.le` has a parameter and an index:

```lean
inductive Nat.le (n : Nat) : Nat → Prop
  | refl : Nat.le n n
  | step : Nat.le n m → Nat.le n (m + 1)
```

The parameter `n` is the number that should be smaller, while the index is the number that should be greater than or equal to `n`. The `refl` constructor is used when both numbers are equal, while the `step` constructor is used when the index is greater than `n`.

From the perspective of evidence, a proof that \\(n \\leq k\\) consists of finding some number \\(d\\) such that \\(n + d = m\\). In Lean, the proof then consists of a `Nat.le.refl` constructor wrapped by \\(d\\) instances of `Nat.le.step`. Each `step` constructor adds one to its index argument, so \\(d\\) `step` constructors adds \\(d\\) to the larger number. For example, evidence that four is less than or equal to seven consists of three `step`s around a `refl`:

```lean
theorem four_le_seven : 4 ≤ 7 :=
  open Nat.le in
  step (step (step refl))
```

The strict less-than relation is defined by adding one to the number on the left:

```lean
def Nat.lt (n m : Nat) : Prop :=
  Nat.le (n + 1) m

instance : LT Nat where
  lt := Nat.lt
```

Evidence that four is strictly less than seven consists of two `step`'s around a `refl`:

```lean
theorem four_lt_seven : 4 < 7 :=
  open Nat.le in
  step (step refl)
```

This is because `4 < 7` is equivalent to `5 ≤ 7`.

### Proving Termination {#proving-termination}

The function `Array.map` transforms an array with a function, returning a new array that contains the result of applying the function to each element of the input array. Writing it as a tail-recursive function follows the usual pattern of delegating to a function that passes the output array in an accumulator. The accumulator is initialized with an empty array. The accumulator-passing helper function also takes an argument that tracks the current index into the array, which starts at `0`:

```lean
def Array.map (f : α → β) (arr : Array α) : Array β :=
  arrayMapHelper f arr Array.empty 0
```

The helper should, at each iteration, check whether the index is still in bounds. If so, it should loop again with the transformed element added to the end of the accumulator and the index incremented by `1`. If not, then it should terminate and return the accumulator. An initial implementation of this code fails because Lean is unable to prove that the array index is valid:

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
```

> **Lean Error**
>
> ```text
> failed to prove index is valid, possible solutions:
>   - Use `have`-expressions to prove the index is valid
>   - Use `a[i]!` notation instead, runtime check is performed, and 'Panic' error message is produced if index is not valid
>   - Use `a[i]?` notation instead, result is an `Option` type
>   - Use `a[i]'h` notation instead, where `h` is a proof that index is valid
> α : Type ?u.7
> β : Type ?u.9
> f : α → β
> arr : Array α
> soFar : Array β
> i : Nat
> ⊢ i < arr.size
> ```

However, the conditional expression already checks the precise condition that the array index's validity demands (namely, `i < arr.size`). Adding a name to the `if` resolves the issue, because it adds an assumption that the array indexing tactic can use:

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if inBounds : i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
```

Lean accepts the modified program, even though the recursive call is not made on an argument to one of the input constructors. In fact, both the accumulator and the index grow, rather than shrinking.

Behind the scenes, Lean's proof automation constructs a termination proof. Reconstructing this proof can make it easier to understand the cases that Lean cannot automatically recognize.

Why does `arrayMapHelper` terminate? Each iteration checks whether the index `i` is still in bounds for the array `arr`. If so, `i` is incremented and the loop repeats. If not, the program terminates. Because `arr.size` is a finite number, `i` can be incremented only a finite number of times. Even though no argument to the function decreases on each call, `arr.size - i` decreases toward zero.

The value that decreases at each recursive call is called a *measure*. Lean can be instructed to use a specific expression as the measure of termination by providing a `termination_by` clause at the end of a definition. For `arrayMapHelper`, the explicit measure looks like this:

```lean
def arrayMapHelper (f : α → β) (arr : Array α)
    (soFar : Array β) (i : Nat) : Array β :=
  if inBounds : i < arr.size then
    arrayMapHelper f arr (soFar.push (f arr[i])) (i + 1)
  else soFar
termination_by arr.size - i
```

A similar termination proof can be used to write `Array.find`, a function that finds the first element in an array that satisfies a Boolean function and returns both the element and its index:

```lean
def Array.find (arr : Array α) (p : α → Bool) :
    Option (Nat × α) :=
  findHelper arr p 0
```

Once again, the helper function terminates because `arr.size - i` decreases as `i` increases:

```lean
def findHelper (arr : Array α) (p : α → Bool)
    (i : Nat) : Option (Nat × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (i, x)
    else findHelper arr p (i + 1)
  else none
```

Adding a question mark to `termination_by` (that is, using `termination_by?`) causes Lean to explicitly suggest the measure that it chose. Clicking `[apply]` replaces `termination_by?` with the suggested measure:

```lean
def findHelper (arr : Array α) (p : α → Bool)
    (i : Nat) : Option (Nat × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (i, x)
    else findHelper arr p (i + 1)
  else none
termination_by?
```

> **Output**
>
> ```text
> Try this:
>   [apply] termination_by arr.size - i
> ```

Not all termination arguments are as quite as simple as this one. However, the basic structure of identifying some expression based on the function's arguments that will decrease in each call occurs in all termination proofs. Sometimes, creativity can be required in order to figure out just why a function terminates, and sometimes Lean requires additional proofs in order to accept that the measure in fact decreases.

### Exercises {#array-termination-exercises}

- Implement a `ForM m (Array α)` instance on arrays using a tail-recursive accumulator-passing function and a `termination_by` clause.
- Reimplement `Array.map`, `Array.find`, and the `ForM` instance using `for`` ... ``in`` ...` loops in the identity monad and compare the resulting code.
- Reimplement array reversal using a `for`` ... ``in`` ...` loop in the identity monad. Compare it to the tail-recursive function.

## More Inequalities {#more-inequalities}

Lean's built-in proof automation is sufficient to check that `arrayMapHelper` and `findHelper` terminate. All that was needed was to provide an expression whose value decreases with each recursive call. However, Lean's built-in automation is not magic, and it often needs some help.

### Merge Sort {#merge-sort}

One example of a function whose termination proof is non-trivial is merge sort on `List`. Merge sort consists of two phases: first, a list is split in half. Each half is sorted using merge sort, and then the results are merged using a function that combines two sorted lists into a larger sorted list. The base cases are the empty list and the singleton list, both of which are already considered to be sorted.

To merge two sorted lists, there are two basic cases to consider:

1. If one of the input lists is empty, then the result is the other list.
2. If both lists are non-empty, then their heads should be compared. The result of the function is the smaller of the two heads, followed by the result of merging the remaining entries of both lists.

This is not structurally recursive on either list. The recursion terminates because an entry is removed from one of the two lists in each recursive call, but it could be either list. Behind the scenes, Lean uses this fact to prove that it terminates:

```lean
def merge [Ord α] (xs : List α) (ys : List α) : List α :=
  match xs, ys with
  | [], _ => ys
  | _, [] => xs
  | x'::xs', y'::ys' =>
    match Ord.compare x' y' with
    | .lt | .eq => x' :: merge xs' (y' :: ys')
    | .gt => y' :: merge (x'::xs') ys'
```

A simple way to split a list is to add each entry in the input list to two alternating output lists:

```lean
def splitList (lst : List α) : (List α × List α) :=
  match lst with
  | [] => ([], [])
  | x :: xs =>
    let (a, b) := splitList xs
    (x :: b, a)
```

This splitting function is structurally recursive.

Merge sort checks whether a base case has been reached. If so, it returns the input list. If not, it splits the input, and merges the result of sorting each half:

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    merge (mergeSort halves.fst) (mergeSort halves.snd)
```

Lean's pattern match compiler is able to tell that the assumption `h` introduced by the `if` that tests whether `xs.length < 2` rules out lists longer than one entry, so there is no “missing cases” error. However, even though this program always terminates, it is not structurally recursive, and Lean is unable to automatically discover a decreasing measure:

> **Lean Error**
>
> ```text
> fail to show termination for
>   mergeSort
> with errors
> failed to infer structural recursion:
> Not considering parameter α of mergeSort:
>   it is unchanged in the recursive calls
> Not considering parameter #2 of mergeSort:
>   it is unchanged in the recursive calls
> Cannot use parameter xs:
>   failed to eliminate recursive application
>     mergeSort halves.fst
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>             xs #1
> 1) 70:11-31  ?  ?
> 2) 70:34-54  _  _
>
> #1: xs.length
>
> Please use `termination_by` to specify a decreasing measure.
> ```

The reason it terminates is that `splitList` always returns lists that are shorter than its input, at least when applied to lists that contain at least two elements. Thus, the length of `halves.fst` and `halves.snd` are less than the length of `xs`. This can be expressed using a `termination_by` clause:

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

With this clause, the error message changes. Instead of complaining that the function isn't structurally recursive, Lean instead points out that it was unable to automatically prove that `(splitList xs).fst.length < xs.length`:

> **Lean Error**
>
> ```text
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> α : Type u_1
> xs : List α
> h : ¬xs.length < 2
> halves : List α × List α := splitList xs
> ⊢ (splitList xs).fst.length < xs.length
> ```

### Splitting a List Makes it Shorter {#splitting-shortens}

It will also be necessary to prove that `(splitList xs).snd.length < xs.length`. Because `splitList` alternates between adding entries to the two lists, it is easiest to prove both statements at once, so the structure of the proof can follow the algorithm used to implement `splitList`. In other words, it is easiest to prove that `∀(lst : List α), (splitList lst).fst.length < lst.length ∧ (splitList lst).snd.length < lst.length`.

Unfortunately, the statement is false. In particular, `splitList []` is `([], [])`. Both output lists have length `0`, which is not less than `0`, the length of the input list. Similarly, `splitList ["basalt"]` evaluates to `(["basalt"], [])`, and `["basalt"]` is not shorter than `["basalt"]`. However, `splitList ["basalt", "granite"]` evaluates to `(["basalt"], ["granite"])`, and both of these output lists are shorter than the input list.

It turns out that the lengths of the output lists are always less than or equal to the length of the input list, but they are only strictly shorter when the input list contains at least two entries. It turns out to be easiest to prove the former statement, then extend it to the latter statement. Begin with a theorem statement:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> ⊢ (splitList lst).fst.length ≤ lst.length ∧ (splitList lst).snd.length ≤ lst.length
> ```

Because `splitList` is structurally recursive on the list, the proof should use induction. The structural recursion in `splitList` fits a proof by induction perfectly: the base case of the induction matches the base case of the recursion, and the inductive step matches the recursive call. The `induction` tactic gives two goals:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => skip
  | cons x xs ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case nil
> α : Type u_1
> ⊢ (splitList []).fst.length ≤ [].length ∧ (splitList []).snd.length ≤ [].length
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> α : Type u_1
> x : α
> xs : List α
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList (x :: xs)).fst.length ≤ (x :: xs).length ∧ (splitList (x :: xs)).snd.length ≤ (x :: xs).length
> ```

The goal for the `nil` case can be proved by invoking the simplifier and instructing it to unfold the definition of `splitList`, because the length of the empty list is less than or equal to the length of the empty list. Similarly, simplifying with `splitList` in the `cons` case places `Nat.succ` around the lengths in the goal:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons
> α : Type u_1
> x : α
> xs : List α
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length ∧ (splitList xs).fst.length ≤ xs.length + 1
> ```

This is because the call to `List.length` consumes the head of the list `x :: xs`, converting it to a `Nat.succ`, in both the length of the input list and the length of the first output list.

Writing `A ∧ B` in Lean is short for `And A B`. `And` is a structure type in the `Prop` universe:

```lean
structure And (a b : Prop) : Prop where
  intro ::
  left : a
  right : b
```

In other words, a proof of `A ∧ B` consists of the `And.intro` constructor applied to a proof of `A` in the `left` field and a proof of `B` in the `right` field.

The `cases` tactic allows a proof to consider each constructor of a datatype or each potential proof of a proposition in turn. It corresponds to a `match` expression without recursion. Using `cases` on a structure results in the structure being broken apart, with an assumption added for each field of the structure, just as a pattern match expression extracts the field of a structure for use in a program. Because structures have only one constructor, using `cases` on a structure does not result in additional goals.

Because `ih` is a proof of `List.length (splitList xs).fst ≤ List.length xs ∧ List.length (splitList xs).snd ≤ List.length xs`, using `cases ih` results in an assumption that `List.length (splitList xs).fst ≤ List.length xs` and an assumption that `List.length (splitList xs).snd ≤ List.length xs`:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length ∧ (splitList xs).fst.length ≤ xs.length + 1
> ```

Because the goal of the proof is also an `And`, the `constructor` tactic can be used to apply `And.intro`, resulting in a goal for each argument:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.left
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).snd.length ≤ xs.length
>
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

The `left` goal is identical to the `left✝` assumption, so the `assumption` tactic dispatches it:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
    case left => assumption
```

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

The `right` goal resembles the `right✝` assumption, except the goal adds a `+ 1` only to the length of the input list. It's time to prove that the inequality holds.

#### Adding One to the Greater Side {#le-succ-of-le}

The inequality needed to prove `splitList_shorter_le` is `∀(n m : Nat), n ≤ m → n ≤ m + 1`. The incoming assumption that `n ≤ m` essentially tracks the difference between `n` and `m` in the number of `Nat.le.step` constructors. Thus, the proof should add an extra `Nat.le.step` in the base case.

Starting out, the statement reads:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> n m : Nat
> ⊢ n ≤ m → n ≤ m + 1
> ```

The first step is to introduce a name for the assumption that `n ≤ m`:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
```

> **Lean Error**
>
> ```text
> unsolved goals
> n m : Nat
> h : n ≤ m
> ⊢ n ≤ m + 1
> ```

The proof is by induction on this assumption:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => skip
  | step _ ih => skip
```

In the case for `refl`, where `n = m`, the goal is to prove that `n ≤ n + 1`:

> **Lean Error**
>
> ```text
> unsolved goals
> case refl
> n m : Nat
> ⊢ n ≤ n + 1
> ```

In the case for `step`, the goal is to prove that `n ≤ m + 1` under the assumption that `n ≤ m`:

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n ≤ m✝.succ + 1
> ```

For the `refl` case, the `step` constructor can be applied:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor
  | step _ ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case refl
> n m : Nat
> ⊢ n.le n
> ```

After `step`, `refl` can be used, which leaves only the goal for `step`:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step _ ih => skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n ≤ m✝.succ + 1
> ```

For the step, applying the `step` constructor transforms the goal into the induction hypothesis:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step _ ih => constructor
```

> **Lean Error**
>
> ```text
> unsolved goals
> case step
> n m m✝ : Nat
> a✝ : n.le m✝
> ih : n ≤ m✝ + 1
> ⊢ n.le (m✝ + 1)
> ```

The final proof is as follows:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => constructor; constructor
  | step => constructor; assumption
```

To reveal what's going on behind the scenes, the `apply` and `exact` tactics can be used to indicate exactly which constructor is being applied. The `apply` tactic solves the current goal by applying a function or constructor whose return type matches, creating new goals for each argument that was not provided, while `exact` fails if any new goals would be needed:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1 := by
  intro h
  induction h with
  | refl => apply Nat.le.step; exact Nat.le.refl
  | step _ ih => apply Nat.le.step; exact ih
```

The proof can be golfed:

```lean
theorem Nat.le_succ_of_le (h : n ≤ m) : n ≤ m + 1:= by
  induction h <;> repeat (first | constructor | assumption)
```

In this short tactic script, both goals introduced by `induction` are addressed using `repeat (first | constructor | assumption)`. The tactic `first | T1 | T2 | ... | Tn` means to use try `T1` through `Tn` in order, using the first tactic that succeeds. In other words, `repeat (first | constructor | assumption)` applies constructors as long as it can, and then attempts to solve the goal using an assumption.

The proof can be shortened even further by using `grind`, which includes a solver for linear arithmetic:

```lean
theorem Nat.le_succ_of_le (h : n ≤ m) : n ≤ m + 1:= by
  grind
```

Finally, the proof can be written as a recursive function:

```lean
theorem Nat.le_succ_of_le : n ≤ m → n ≤ m + 1
  | .refl => .step .refl
  | .step h => .step (Nat.le_succ_of_le h)
```

Each style of proof can be appropriate to different circumstances. The detailed proof script is useful in cases where beginners may be reading the code, or where the steps of the proof provide some kind of insight. The short, highly-automated proof script is typically easier to maintain, because automation is frequently both flexible and robust in the face of small changes to definitions and datatypes. The recursive function is typically both harder to understand from the perspective of mathematical proofs and harder to maintain, but it can be a useful bridge for programmers who are beginning to work with interactive theorem proving.

#### Finishing the Proof {#finishing-splitList-shorter-proof}

Now that both helper theorems have been proved, the rest of `splitList_shorter_le` will be completed quickly. The current proof state has one goal remaining:

> **Lean Error**
>
> ```text
> unsolved goals
> case cons.intro.right
> α : Type u_1
> x : α
> xs : List α
> left✝ : (splitList xs).fst.length ≤ xs.length
> right✝ : (splitList xs).snd.length ≤ xs.length
> ⊢ (splitList xs).fst.length ≤ xs.length + 1
> ```

Using `Nat.le_succ_of_le` together with the `right✝` assumption completes the proof:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  induction lst with
  | nil => simp [splitList]
  | cons x xs ih =>
    simp [splitList]
    cases ih
    constructor
    case left => assumption
    case right =>
      apply Nat.le_succ_of_le
      assumption
```

The next step is to return to the actual theorem that is needed to prove that merge sort terminates: that so long as a list has at least two entries, both results of splitting it are strictly shorter.

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x✝ : lst.length ≥ 2
> ⊢ (splitList lst).fst.length < lst.length ∧ (splitList lst).snd.length < lst.length
> ```

Pattern matching works just as well in tactic scripts as it does in programs. Because `lst` has at least two entries, they can be exposed with `match`, which also refines the type through dependent pattern matching:

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    skip
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList (x :: y :: xs)).fst.length < (x :: y :: xs).length ∧
>   (splitList (x :: y :: xs)).snd.length < (x :: y :: xs).length
> ```

Simplifying using `splitList` removes `x` and `y`, resulting in the computed lengths of lists each gaining a `+ 1`:

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList xs).fst.length < xs.length + 1 ∧ (splitList xs).snd.length < xs.length + 1
> ```

Replacing `simp` with `simp +arith` removes these `+ 1`s, because `simp +arith` makes use of the fact that `n + 1 < m + 1` implies `n < m`:

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp +arith [splitList]
```

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type u_1
> lst : List α
> x y : α
> xs : List α
> x✝ : (x :: y :: xs).length ≥ 2
> ⊢ (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ```

This goal now matches `splitList_shorter_le`, which can be used to conclude the proof:

```lean
theorem splitList_shorter (lst : List α) (_ : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length ∧
      (splitList lst).snd.length < lst.length := by
  match lst with
  | x :: y :: xs =>
    simp +arith [splitList]
    apply splitList_shorter_le
```

The facts needed to prove that `mergeSort` terminates can be pulled out of the resulting `And`:

```lean
theorem splitList_shorter_fst (lst : List α) (h : lst.length ≥ 2) :
    (splitList lst).fst.length < lst.length :=
  splitList_shorter lst h |>.left

theorem splitList_shorter_snd (lst : List α) (h : lst.length ≥ 2) :
    (splitList lst).snd.length < lst.length :=
  splitList_shorter lst h |>.right
```

#### A Simpler Proof {#splitList-shorter-le-simpler-proof}

Instead of using ordinary induction, `splitList_shorter_le` can be proved using functional induction, resulting in one case for each branch of `splitList`:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  fun_induction splitList with
  | case1 => skip
  | case2 x xs a b splitEq ih => skip
```

The first case matches the base case of `splitList`. *Both* applications of `splitList` have been replaced by the result of this first branch:

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> α : Type u_1
> ⊢ ([], []).fst.length ≤ [].length ∧ ([], []).snd.length ≤ [].length
> ```

The second case matches the recursive branch of `splitList`. In addition to the induction hypothesis, the value of the `let` in `splitList` is tracked in an assumption:

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> α : Type u_1
> x : α
> xs a b : List α
> splitEq : splitList xs = (a, b)
> ih : (splitList xs).fst.length ≤ xs.length ∧ (splitList xs).snd.length ≤ xs.length
> ⊢ (x :: b, a).fst.length ≤ (x :: xs).length ∧ (x :: b, a).snd.length ≤ (x :: xs).length
> ```

While the second case looks a bit complicated, everything needed to complete the proof is present. Indeed, `grind` can prove both goals immediately:

```lean
theorem splitList_shorter_le (lst : List α) :
    (splitList lst).fst.length ≤ lst.length ∧
      (splitList lst).snd.length ≤ lst.length := by
  fun_induction splitList <;> grind
```

### Merge Sort Terminates {#merge-sort-terminates}

Merge sort has two recursive calls, one for each sub-list returned by `splitList`. Each recursive call will require a proof that the length of the list being passed to it is shorter than the length of the input list. It's usually convenient to write a termination proof in two steps: first, write down the propositions that will allow Lean to verify termination, and then prove them. Otherwise, it's possible to put a lot of effort into proving the propositions, only to find out that they aren't quite what's needed to establish that the recursive calls are on smaller inputs.

The `sorry` tactic can prove any goal, even false ones. It isn't intended for use in production code or final proofs, but it is a convenient way to “sketch out” a proof or program ahead of time. Any definitions or theorems that use `sorry` are annotated with a warning.

The initial sketch of `mergeSort`'s termination argument that uses `sorry` can be written by copying the goals that Lean couldn't prove into `have`-expressions. In Lean, `have` is similar to `let`. When using `have`, the name is optional. Typically, `let` is used to define names that refer to interesting values, while `have` is used to locally prove propositions that can be found when Lean is searching for evidence that an array lookup is in-bounds or that a function terminates.

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : halves.fst.length < xs.length := by
      sorry
    have : halves.snd.length < xs.length := by
      sorry
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

The warning is located on the name `mergeSort`:

> **Lean Warning**
>
> ```text
> declaration uses `sorry`
> ```

Because there are no errors, the proposed propositions are enough to establish termination.

The proofs begin by applying the helper theorems:

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

Both proofs fail, because `splitList_shorter_fst` and `splitList_shorter_snd` both require a proof that `xs.length ≥ 2`:

> **Lean Error**
>
> ```text
> unsolved goals
> α : Type ?u.3
> inst✝ : Ord α
> xs : List α
> h : ¬xs.length < 2
> halves : List α × List α := ⋯
> ⊢ xs.length ≥ 2
> ```

To check that this will be enough to complete the proof, add it using `sorry` and check for errors:

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : xs.length ≥ 2 := by sorry
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
      assumption
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
      assumption
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

Once again, there is only a warning.

> **Lean Warning**
>
> ```text
> declaration uses `sorry`
> ```

There is one promising assumption available: `h : ¬List.length xs < 2`, which comes from the `if`. Clearly, if it is not the case that `xs.length < 2`, then `xs.length ≥ 2`. The `grind` tactic solves this goal, and the program is now complete:

```lean
def mergeSort [Ord α] (xs : List α) : List α :=
  if h : xs.length < 2 then
    match xs with
    | [] => []
    | [x] => [x]
  else
    let halves := splitList xs
    have : xs.length ≥ 2 := by
      grind
    have : halves.fst.length < xs.length := by
      apply splitList_shorter_fst
      assumption
    have : halves.snd.length < xs.length := by
      apply splitList_shorter_snd
      assumption
    merge (mergeSort halves.fst) (mergeSort halves.snd)
termination_by xs.length
```

The function can be tested on examples:

```lean
#eval mergeSort ["soapstone", "geode", "mica", "limestone"]
```

> **Output**
>
> ```text
> ["geode", "limestone", "mica", "soapstone"]
> ```

```lean
#eval mergeSort [5, 3, 22, 15]
```

> **Output**
>
> ```text
> [3, 5, 15, 22]
> ```

### Division as Iterated Subtraction {#division-as-iterated-subtraction}

Just as multiplication is iterated addition and exponentiation is iterated multiplication, division can be understood as iterated subtraction. The [very first description of recursive functions in this book](getting-to-know.md#recursive-functions) presents a version of division that terminates when the divisor is not zero, but that Lean does not accept. Proving that division terminates requires the use of a fact about inequalities.

Lean cannot prove that this definition of division terminates:

```lean
def div (n k : Nat) : Nat :=
  if n < k then
    0
  else
    1 + div (n - k) k
```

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

That's a good thing, because it doesn't! When `k` is `0`, value of `n` does not decrease, so the program is an infinite loop.

Rewriting the function to take evidence that `k` is not `0` allows Lean to automatically prove termination:

```lean
def div (n k : Nat) (ok : k ≠ 0) : Nat :=
  if h : n < k then
    0
  else
    1 + div (n - k) k ok
```

This definition of `div` terminates because the first argument `n` is smaller on each recursive call. This can be expressed using a `termination_by` clause:

```lean
def div (n k : Nat) (ok : k ≠ 0) : Nat :=
  if h : n < k then
    0
  else
    1 + div (n - k) k ok
termination_by n
```

### Exercises {#inequalities-exercises}

Prove the following theorems without using `grind`:

- For all natural numbers \\(n\\), \\(0 \< n + 1\\).
- For all natural numbers \\(n\\), \\(0 \\leq n\\).
- For all natural numbers \\(n\\) and \\(k\\), \\((n + 1) - (k + 1) = n - k\\)
- For all natural numbers \\(n\\) and \\(k\\), if \\(k \< n\\) then \\(n \\neq 0\\)
- For all natural numbers \\(n\\), \\(n - n = 0\\)
- For all natural numbers \\(n\\) and \\(k\\), if \\(n + 1 \< k\\) then \\(n \< k\\)

## Bounded Numbers {#Fin}

The `GetElem` instance for `Array` and `Nat` requires a proof that the provided `Nat` is smaller than the array. In practice, these proofs often end up being passed to functions along with the indices. Rather than passing an index and a proof separately, a type called `Fin` can be used to bundle up the index and the proof into a single value. This can make code easier to read.

The type `Fin n` represents numbers that are strictly less than `n`. In other words, `Fin 3` describes `0`, `1`, and `2`, while `Fin 0` has no values at all. The definition of `Fin` resembles `Subtype`, as a `Fin n` is a structure that contains a `Nat` and a proof that it is less than `n`:

```lean
structure Fin (n : Nat) where
  val  : Nat
  isLt : LT.lt val n
```

Lean includes instances of `ToString` and `OfNat` that allow `Fin` values to be conveniently used as numbers. In other words, the output of `#eval (5 : Fin 8)` is `5`, rather than something like `{val := 5, isLt := _}`.

Instead of failing when the provided number is larger than the bound, the `OfNat` instance for `Fin` returns a value modulo the bound. This means that `#eval (45 : Fin 10)` results in `5` rather than a compile-time error.

In a return type, a `Fin` returned as a found index makes its connection to the data structure in which it was found more clear. The `Array.find` in the [previous section](programming-proving-and-performance.md#proving-termination) returns an index that the caller cannot immediately use to perform lookups into the array, because the information about its validity has been lost. A more specific type results in a value that can be used without making the program significantly more complicated:

```lean
def findHelper (arr : Array α) (p : α → Bool) (i : Nat) :
    Option (Fin arr.size × α) :=
  if h : i < arr.size then
    let x := arr[i]
    if p x then
      some (⟨i, h⟩, x)
    else findHelper arr p (i + 1)
  else none
```

```lean
def Array.find (arr : Array α) (p : α → Bool) : Option (Fin arr.size × α) :=
  findHelper arr p 0
```

### Exercise {#Fin-exercises}

Write a function `Fin.next? : Fin n → Option (Fin n)` that returns the next largest `Fin` when it would be in bounds, or `none` if not. Check that

```lean
#eval (3 : Fin 8).next?
```

outputs

> **Output**
>
> ```text
> some 4
> ```

and that

```lean
#eval (7 : Fin 8).next?
```

outputs

> **Output**
>
> ```text
> none
> ```

## Insertion Sort and Array Mutation {#insertion-sort-mutation}

While insertion sort does not have the optimal worst-case time complexity for a sorting algorithm, it still has a number of useful properties:

- It is simple and straightforward to implement and understand
- It is an in-place algorithm, requiring no additional space to run
- It is a stable sort
- It is fast when the input is already almost sorted

In-place algorithms are particularly useful in Lean due to the way it manages memory. In some cases, operations that would normally copy an array can be optimized into mutation. This includes swapping elements in an array.

Most languages and run-time systems with automatic memory management, including JavaScript, the JVM, and .NET, use tracing garbage collection. When memory needs to be reclaimed, the system starts at a number of *roots* (such as the call stack and global values) and then determines which values can be reached by recursively chasing pointers. Any values that can't be reached are deallocated, freeing memory.

Reference counting is an alternative to tracing garbage collection that is used by a number of languages, including Python, Swift, and Lean. In a system with reference counting, each object in memory has a field that tracks how many references there are to it. When a new reference is established, the counter is incremented. When a reference ceases to exist, the counter is decremented. When the counter reaches zero, the object is immediately deallocated.

Reference counting has one major disadvantage compared to a tracing garbage collector: circular references can lead to memory leaks. If object \\(A\\) references object \\(B\\) , and object \\(B\\) references object \\(A\\), they will never be deallocated, even if nothing else in the program references either \\(A\\) or \\(B\\). Circular references result either from uncontrolled recursion or from mutable references. Because Lean supports neither, it is impossible to construct circular references.

Reference counting means that the Lean runtime system's primitives for allocating and deallocating data structures can check whether a reference count is about to fall to zero, and re-use an existing object instead of allocating a new one. This is particularly important when working with large arrays.

An implementation of insertion sort for Lean arrays should satisfy the following criteria:

1. Lean should accept the function without a `partial` annotation
2. If passed an array to which there are no other references, it should modify the array in-place rather than allocating a new one

The first criterion is easy to check: if Lean accepts the definition, then it is satisfied. The second, however, requires a means of testing it. Lean provides a built-in function called `dbgTraceIfShared` with the following signature:

```lean
#check dbgTraceIfShared
```

> **Output**
>
> ```text
> dbgTraceIfShared.{u} {α : Type u} (s : String) (a : α) : α
> ```

It takes a string and a value as arguments, and prints a message that uses the string to standard error if the value has more than one reference, returning the value. This is not, strictly speaking, a pure function. However, it is intended to be used only during development to check that a function is in fact able to re-use memory rather than allocating and copying.

When learning to use `dbgTraceIfShared`, it's important to know that `#eval` will report that many more values are shared than in compiled code. This can be confusing. It's important to build an executable with `lake` rather than experimenting in an editor.

Insertion sort consists of two loops. The outer loop moves a pointer from left to right across the array to be sorted. After each iteration, the region of the array to the left of the pointer is sorted, while the region to the right may not yet be sorted. The inner loop takes the element pointed to by the pointer and moves it to the left until the appropriate location has been found and the loop invariant has been restored. In other words, each iteration inserts the next element of the array into the appropriate location in the sorted region.

### The Inner Loop {#inner-insertion-sort-loop}

The inner loop of insertion sort can be implemented as a tail-recursive function that takes the array and the index of the element being inserted as arguments. The element being inserted is repeatedly swapped with the element to its left until either the element to the left is smaller or the beginning of the array is reached. The inner loop is structurally recursive on the `Nat` that is inside the `Fin` used to index into the array:

```lean
def insertSorted [Ord α] (arr : Array α) (i : Fin arr.size) : Array α :=
  match i with
  | ⟨0, _⟩ => arr
  | ⟨i' + 1, _⟩ =>
    match Ord.compare arr[i'] arr[i] with
    | .lt | .eq => arr
    | .gt =>
      insertSorted (arr.swap i' i) ⟨i', by grind⟩
```

If the index `i` is `0`, then the element being inserted into the sorted region has reached the beginning of the region and is the smallest. If the index is `i' + 1`, then the element at `i'` should be compared to the element at `i`. Note that while `i` is a `Fin arr.size`, `i'` is just a `Nat` because it results from the `val` field of `i`. Nonetheless, the proof automation used for checking array index notation includes a solver for linear integer arithmetic, so `i'` is automatically usable as an index.

The two elements are looked up and compared. If the element to the left is less than or equal to the element being inserted, then the loop is finished and the invariant has been restored. If the element to the left is greater than the element being inserted, then the elements are swapped and the inner loop begins again. `Array.swap` takes both of its indices as `Nat`s, using the same tactics as array indexing behind the scenes to ensure that they are in bounds.

Nonetheless, the `Fin` used for the recursive call needs a proof that `i'` is in bounds for the result of swapping two elements. The `grind` tactic's database contains the fact that swapping two elements of an array doesn't change its size. Combining this with the fact that `i' + 1` is in bounds for the original array, `grind` can conclude that `i'` is in bounds after the swap.

### The Outer Loop {#outer-insertion-sort-loop}

The outer loop of insertion sort moves the pointer from left to right, invoking `insertSorted` at each iteration to insert the element at the pointer into the correct position in the array. The basic form of the loop resembles the implementation of `Array.map`:

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
```

An error occurs because there is no argument that decreases at every recursive call:

> **Lean Error**
>
> ```text
> fail to show termination for
>   insertionSortLoop
> with errors
> failed to infer structural recursion:
> Not considering parameter α of insertionSortLoop:
>   it is unchanged in the recursive calls
> Not considering parameter #2 of insertionSortLoop:
>   it is unchanged in the recursive calls
> Cannot use parameter arr:
>   the type Array α does not have a `.brecOn` recursor
> Cannot use parameter i:
>   failed to eliminate recursive application
>     insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
>
>
> Could not find a decreasing measure.
> The basic measures relate at each recursive call as follows:
> (<, ≤, =: relation proved, ? all proofs failed, _: no proof attempted)
>             arr i #1
> 1) 319:4-55   ? ?  ?
>
> #1: arr.size - i
>
> Please use `termination_by` to specify a decreasing measure.
> ```

While Lean can prove that a `Nat` that increases towards a constant bound at each iteration leads to a terminating function, this function has no constant bound because the array is replaced with the result of calling `insertSorted` at each iteration.

Before constructing the termination proof, it can be convenient to test the definition with a `partial` modifier to make sure that it returns the expected answers:

```lean
partial def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
```

```lean
#eval insertionSortLoop #[5, 17, 3, 8] 0
```

> **Output**
>
> ```text
> #[3, 5, 8, 17]
> ```

```lean
#eval insertionSortLoop #["metamorphic", "igneous", "sedimentary"] 0
```

> **Output**
>
> ```text
> #["igneous", "metamorphic", "sedimentary"]
> ```

#### Termination {#insertionSortLoop-termination}

Once again, the function terminates because the difference between the index and the size of the array being processed decreases on each recursive call. This time, however, Lean does not accept the `termination_by`:

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

> **Lean Error**
>
> ```text
> failed to prove termination, possible solutions:
>   - Use `have`-expressions to prove the remaining goals
>   - Use `termination_by` to specify a different well-founded relation
>   - Use `decreasing_by` to specify your own tactic for discharging this kind of goal
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Nat
> h : i < arr.size
> ⊢ (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i
> ```

The problem is that Lean has no way to know that `insertSorted` returns an array that's the same size as the one it is passed. In order to prove that `insertionSortLoop` terminates, it is necessary to first prove that `insertSorted` doesn't change the size of the array. Copying the unproved termination condition from the error message to the function and “proving” it with `sorry` allows the function to be temporarily accepted:

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      sorry
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

> **Lean Warning**
>
> ```text
> declaration uses `sorry`
> ```

Because `insertSorted` is structurally recursive on the index of the element being inserted, the proof should be by induction on the index. In the base case, the array is returned unchanged, so its length certainly does not change. For the inductive step, the induction hypothesis is that a recursive call on the next smaller index will not change the length of the array. There are two cases two consider: either the element has been fully inserted into the sorted region and the array is returned unchanged, in which case the length is also unchanged, or the element is swapped with the next one before the recursive call. However, swapping two elements in an array doesn't change the size of it, and the induction hypothesis states that the recursive call with the next index returns an array that's the same size as its argument. Thus, the size remains unchanged.

Translating this English-language theorem statement to Lean and proceeding using the techniques from this chapter is enough to prove the base case and make progress in the inductive step:

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
```

The simplification using `insertSorted` in the inductive step revealed the pattern match in `insertSorted`:

> **Lean Error**
>
> ```text
> unsolved goals
> case succ
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> ⊢ (match compare arr[j'] arr[j' + 1] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size =
>   arr.size
> ```

When faced with a goal that includes `if` or `match`, the `split` tactic (not to be confused with the `splitList` function used in the definition of merge sort) replaces the goal with one new goal for each path of control flow:

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split
```

Because it typically doesn't matter *how* a statement was proved, but only *that* it was proved, proofs in Lean's output are typically replaced by `⋯`. Additionally, each new goal has an assumption that indicates which branch led to that goal, named `heq✝` in this case:

> **Lean Error**
>
> ```text
> unsolved goals
> case h_1
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.lt
> ⊢ arr.size = arr.size
>
> case h_2
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.eq
> ⊢ arr.size = arr.size
>
> case h_3
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

Rather than write proofs for both simple cases, adding `<;> try rfl` after `split` causes the two straightforward cases to disappear immediately, leaving only a single goal:

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split <;> try rfl
```

> **Lean Error**
>
> ```text
> unsolved goals
> case h_3
> α : Type u_1
> inst✝ : Ord α
> arr : Array α
> i : Fin arr.size
> j' : Nat
> ih : ∀ (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

Unfortunately, the induction hypothesis is not strong enough to prove this goal. The induction hypothesis states that calling `insertSorted` on `arr` leaves the size unchanged, but the proof goal is to show that the result of the recursive call with the result of swapping leaves the size unchanged. Successfully completing the proof requires an induction hypothesis that works for *any* array that is passed to `insertSorted` together with the smaller index as an argument

It is possible to get a strong induction hypothesis by using the `generalizing` option to the `induction` tactic. This option brings additional assumptions from the context into the statement that's used to generate the base case, the induction hypothesis, and the goal to be shown in the inductive step. Generalizing over `arr` leads to a stronger hypothesis:

```lean
theorem insert_sorted_size_eq [Ord α] (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  match i with
  | ⟨j, isLt⟩ =>
    induction j generalizing arr with
    | zero => simp [insertSorted]
    | succ j' ih =>
      simp [insertSorted]
      split <;> try rfl
```

In the resulting goal, `arr` is now part of a “for all” statement in the inductive hypothesis:

> **Lean Error**
>
> ```text
> unsolved goals
> case h_3
> α : Type u_1
> inst✝ : Ord α
> j' : Nat
> ih : ∀ (arr : Array α) (i : Fin arr.size) (isLt : j' < arr.size), (insertSorted arr ⟨j', isLt⟩).size = arr.size
> arr : Array α
> i : Fin arr.size
> isLt : j' + 1 < arr.size
> x✝ : Ordering
> heq✝ : compare arr[j'] arr[j' + 1] = Ordering.gt
> ⊢ (insertSorted (arr.swap j' (j' + 1) ⋯ ⋯) ⟨j', ⋯⟩).size = arr.size
> ```

However, this whole proof is beginning to get unmanageable. The next step would be to introduce a variable standing for the length of the result of swapping, show that it is equal to `arr.size`, and then show that this variable is also equal to the length of the array that results from the recursive call. These equality statements can then be chained together to prove the goal. It's much easier, however, to use functional induction:

```lean
theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted with
  | case1 arr => skip
  | case2 arr i this isLt => skip
  | case3 arr i this isEq => skip
  | case4 arr i this isGt ih => skip
```

The first goal is the case for index `0`. Here, the array is not modified, so proving that its size is unmodified will not require any complicated steps:

> **Lean Error**
>
> ```text
> unsolved goals
> case case1
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> isLt✝ : 0 < arr.size
> ⊢ arr.size = arr.size
> ```

The next two goals are the same, and cover the `.lt` and `.eq` cases for the element comparison. The local assumptions `isLt` and `isEq` will allow the correct branch of the `match` to be selected:

> **Lean Error**
>
> ```text
> unsolved goals
> case case2
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isLt : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.lt
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

> **Lean Error**
>
> ```text
> unsolved goals
> case case3
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isEq : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.eq
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

In the final case, once the `match` is reduced, there will be some work left to do to prove that the next step of the insertion preserves the size of the array. In particular, the induction hypothesis states that the size of the next step is equal to the size of the result of the swap, but the desired conclusion is that it's equal to the size of the original array:

> **Lean Error**
>
> ```text
> unsolved goals
> case case4
> α : Type u_1
> inst✝ : Ord α
> arr✝ arr : Array α
> i : Nat
> this : i + 1 < arr.size
> isGt : compare arr[i] arr[⟨i.succ, this⟩] = Ordering.gt
> ih : (insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size = (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯).size
> ⊢ (match compare arr[i] arr[⟨i.succ, this⟩] with
>     | Ordering.lt => arr
>     | Ordering.eq => arr
>     | Ordering.gt => insertSorted (arr.swap i ↑⟨i.succ, this⟩ ⋯ ⋯) ⟨i, ⋯⟩).size =
>   arr.size
> ```

The `grind` tactic can take care of all four cases:

```lean
theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted <;> grind
```

This proof can now be used to replace the `sorry` in `insertionSortLoop`. In particular, this theorem allows `grind` to succeed:

```lean
def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      grind [insert_sorted_size_eq]
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i
```

### The Driver Function {#insertion-sort-driver-function}

Insertion sort itself calls `insertionSortLoop`, initializing the index that demarcates the sorted region of the array from the unsorted region to `0`:

```lean
def insertionSort [Ord α] (arr : Array α) : Array α :=
   insertionSortLoop arr 0
```

A few quick tests show the function is at least not blatantly wrong:

```lean
#eval insertionSort #[3, 1, 7, 4]
```

> **Output**
>
> ```text
> #[1, 3, 4, 7]
> ```

```lean
#eval insertionSort #[ "quartz", "marble", "granite", "hematite"]
```

> **Output**
>
> ```text
> #["granite", "hematite", "marble", "quartz"]
> ```

### Is This Really Insertion Sort? {#insertion-sort-in-place}

Insertion sort is *defined* to be an in-place sorting algorithm. What makes it useful, despite its quadratic worst-case run time, is that it is a stable sorting algorithm that doesn't allocate extra space and that handles almost-sorted data efficiently. If each iteration of the inner loop allocated a new array, then the algorithm wouldn't *really* be insertion sort.

Lean's array operations, such as `Array.set` and `Array.swap`, check whether the array in question has a reference count that is greater than one. If so, then the array is visible to multiple parts of the code, which means that it must be copied. Otherwise, Lean would no longer be a pure functional language. However, when the reference count is exactly one, there are no other potential observers of the value. In these cases, the array primitives mutate the array in place. What other parts of the program don't know can't hurt them.

Lean's proof logic works at the level of pure functional programs, not the underlying implementation. This means that the best way to discover whether a program unnecessarily copies data is to test it. Adding calls to `dbgTraceIfShared` at each point where mutation is desired causes the provided message to be printed to `stderr` when the value in question has more than one reference.

Insertion sort has precisely one place that is at risk of copying rather than mutating: the call to `Array.swap`. Replacing `arr.swap i' i` with `(dbgTraceIfShared "array to swap" arr).swap i' i` causes the program to emit `shared RC array to swap` whenever it is unable to mutate the array. However, this change to the program changes the proofs as well, because now there's a call to an additional function. Adding a local assumption that `dbgTraceIfShared` preserves the length of its argument and adding it to some calls to `grind` is enough to fix the program and proofs.

The complete instrumented code for insertion sort is:

```lean
def insertSorted [Ord α] (arr : Array α) (i : Fin arr.size) : Array α :=
  match i with
  | ⟨0, _⟩ => arr
  | ⟨i' + 1, _⟩ =>
    have : i' < arr.size := by
      grind
    match Ord.compare arr[i'] arr[i] with
    | .lt | .eq => arr
    | .gt =>
      have : (dbgTraceIfShared "array to swap" arr).size = arr.size := by
        grind [dbgTraceIfShared]
      insertSorted
        ((dbgTraceIfShared "array to swap" arr).swap i' i)
        ⟨i', by grind [dbgTraceIfShared]⟩

theorem insert_sorted_size_eq [Ord α]
    (arr : Array α) (i : Fin arr.size) :
    (insertSorted arr i).size = arr.size := by
  fun_induction insertSorted <;> grind [dbgTraceIfShared]

def insertionSortLoop [Ord α] (arr : Array α) (i : Nat) : Array α :=
  if h : i < arr.size then
    have : (insertSorted arr ⟨i, h⟩).size - (i + 1) < arr.size - i := by
      grind [insert_sorted_size_eq]
    insertionSortLoop (insertSorted arr ⟨i, h⟩) (i + 1)
  else
    arr
termination_by arr.size - i

def insertionSort [Ord α] (arr : Array α) : Array α :=
  insertionSortLoop arr 0
```

A bit of cleverness is required to check whether the instrumentation actually works. First off, the Lean compiler aggressively optimizes function calls away when all their arguments are known at compile time. Simply writing a program that applies `insertionSort` to a large array is not sufficient, because the resulting compiled code may contain only the sorted array as a constant. The easiest way to ensure that the compiler doesn't optimize away the sorting routine is to read the array from `stdin`. Secondly, the compiler performs dead code elimination. Adding extra `let`s to the program won't necessarily result in more references in running code if the `let`-bound variables are never used. To ensure that the extra reference is not eliminated entirely, it's important to ensure that the extra reference is somehow used.

The first step in testing the instrumentation is to write `getLines`, which reads an array of lines from standard input:

```lean
def getLines : IO (Array String) := do
  let stdin ← IO.getStdin
  let mut lines : Array String := #[]
  let mut currLine ← stdin.getLine
  while !currLine.isEmpty do
     -- Drop trailing newline:
    lines := lines.push (currLine.dropEnd 1).copy
    currLine ← stdin.getLine
  pure lines
```

`IO.FS.Stream.getLine` returns a complete line of text, including the trailing newline. It returns `""` when the end-of-file marker has been reached.

Next, two separate `main` routines are needed. Both read the array to be sorted from standard input, ensuring that the calls to `insertionSort` won't be replaced by their return values at compile time. Both then print to the console, ensuring that the calls to `insertionSort` won't be optimized away entirely. One of them prints only the sorted array, while the other prints both the sorted array and the original array. The second function should trigger a warning that `Array.swap` had to allocate a new array:

```lean
def mainUnique : IO Unit := do
  let lines ← getLines
  for line in insertionSort lines do
    IO.println line

def mainShared : IO Unit := do
  let lines ← getLines
  IO.println "--- Sorted lines: ---"
  for line in insertionSort lines do
    IO.println line

  IO.println ""
  IO.println "--- Original data: ---"
  for line in lines do
    IO.println line
```

The actual `main` simply selects one of the two main actions based on the provided command-line arguments:

```lean
def main (args : List String) : IO UInt32 := do
  match args with
  | ["--shared"] => mainShared; pure 0
  | ["--unique"] => mainUnique; pure 0
  | _ =>
    IO.println "Expected either \"--shared\" or \"--unique\""
    pure 1
```

Running it with no arguments produces the expected usage information:

The file `test-data` contains the following rocks:

```text
schist
feldspar
diorite
pumice
obsidian
shale
gneiss
marble
flint

```

Using the instrumented insertion sort on these rocks results them being printed in alphabetical order:

However, the version in which a reference is retained to the original array results in a notification on `stderr` (namely, `shared RC array to swap`) from the first call to `Array.swap`:

The fact that only a single `shared RC` notification appears means that the array is copied only once. This is because the copy that results from the call to `Array.swap` is itself unique, so no further copies need to be made. In an imperative language, subtle bugs can result from forgetting to explicitly copy an array before passing it by reference. When running `sort --shared`, the array is copied as needed to preserve the pure functional meaning of Lean programs, but no more.

### Other Opportunities for Mutation {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Insertion-Sort-and-Array-Mutation--Other-Opportunities-for-Mutation}

The use of mutation instead of copying when references are unique is not limited to array update operators. Lean also attempts to “recycle” constructors whose reference counts are about to fall to zero, reusing them instead of allocating new data. This means, for instance, that `List.map` will mutate a linked list in place, at least in cases when nobody could possibly notice. One of the most important steps in optimizing hot loops in Lean code is making sure that the data being modified is not referred to from multiple locations.

### Exercises {#insertion-sort-exercises}

- Write a function that reverses arrays. Test that if the input array has a reference count of one, then your function does not allocate a new array.
- Implement either merge sort or quicksort for arrays. Prove that your implementation terminates, and test that it doesn't allocate more arrays than expected. This is a challenging exercise!

## Special Types {#runtime-special-types}

Understanding the representation of data in memory is very important. Usually, the representation can be understood from the definition of a datatype. Each constructor corresponds to an object in memory that has a header that includes a tag and a reference count. The constructor's arguments are each represented by a pointer to some other object. In other words, `List` really is a linked list and extracting a field from a `structure` really does just chase a pointer.

There are, however, some important exceptions to this rule. A number of types are treated specially by the compiler. For example, the type `UInt32` is defined as `Fin (2 ^ 32)`, but it is replaced at run-time with an actual native implementation based on machine words. Similarly, even though the definition of `Nat` suggests an implementation similar to `List Unit`, the actual run-time representation uses immediate machine words for sufficiently-small numbers and an efficient arbitrary-precision arithmetic library for larger numbers. The Lean compiler translates from definitions that use pattern matching into the appropriate operations for this representation, and calls to operations like addition and subtraction are mapped to fast operations from the underlying arithmetic library. After all, addition should not take time linear in the size of the addends.

The fact that some types have special representations also means that care is needed when working with them. Most of these types consist of a `structure` that is treated specially by the compiler. With these structures, using the constructor or the field accessors directly can trigger expensive conversions between efficient representations and representations designed for use in proofs.

For example, arrays are defined as structures that wrap linked lists. In compiled code, they are represented as efficient dynamic arrays, and applying the constructor `Array.mk` to a list converts the list to such an efficient array, which takes linear time. The field accessor `toList` converts the array back to a linked list, which also takes linear time. This definition of `Array` exists entirely to make it easier to prove things about arrays, and these conversions should be avoided in code that is intended to be run. Similarly, `String` is defined as a structure that contains an array of bytes together with a proof that the bytes are valid UTF-8, but the run-time representation additionally includes a field that caches the number of characters in the string. Applying the constructor to a byte array can only be done when the byte array is valid, so there's no need to check that the bytes are in fact a UTF-8 sequence, but the character count is computed in linear time. The accessor `toByteArray` allocates a new byte array object and copies the underlying bytes, taking linear time and space. Many of the basic operations on strings are replaced by the compiler with efficient versions that mutate the run-time version of the string when possible instead of allocating a new one.

Both types themselves and proofs of propositions are completely erased from compiled code. In other words, they take up no space, and any computations that might have been performed as part of a proof are similarly erased. This means that proofs can take advantage of the convenient interface to arrays as inductively-defined lists, including using induction to prove things about them, without imposing slow conversion steps while the program is running. For these built-in types, a convenient logical representation of the data does not imply that the program must be slow.

If a structure type has only a single non-type non-proof field, then the constructor itself disappears at run time, being replaced with its single argument. In other words, a subtype is represented identically to its underlying type, rather than with an extra layer of indirection. Similarly, `Fin` is just `Nat` in memory, and single-field structures can be created to keep track of different uses of `Nat`s or `String`s without paying a performance penalty. If a constructor has no non-type non-proof arguments, then the constructor also disappears and is replaced with a constant value where the pointer would otherwise be used. This means that `true`, `false`, and `none` are constant values, rather than pointers to heap-allocated objects.

The following types have special representations:

- Type
- Logical representation
- Run-time Representation
- `Nat`
- Unary, with one pointer from each `Nat.succ`
- Efficient arbitrary-precision integers
- `Int`
- A sum type with constructors for positive or negative values, each containing a `Nat`
- Efficient arbitrary-precision integers
- `BitVec w`
- A `Fin` with an appropriate bound \\(2^w\\)
- Efficient arbitrary-precision integers
- `UInt8`, `UInt16`, `UInt32`, `UInt64`, `USize`
- A bitvector of the correct width
- Fixed-precision machine integers
- `Int8`, `Int16`, `Int32`, `Int64`, `ISize`
- A wrapped unsigned integer of the same width
- Fixed-precision machine integers
- `Char`
- A `UInt32` paired with a proof that it's a valid code point
- Ordinary characters
- `String`
- A structure that contains a `ByteArray` in a field called `toByteArray`, along with a proof that the array is valid UTF-8
- UTF-8-encoded string and character count
- `Array α`
- A structure that contains a `List α` in a field called `toList`
- Packed arrays of pointers to `α` values
- `Sort u`
- A type
- Erased completely
- Proofs of propositions
- Whatever data is suggested by the proposition when considered as a type of evidence
- Erased completely

### Exercise {#runtime-special-types-exercise}

The [definition of `Pos`](type-classes.md#positive-numbers) does not take advantage of Lean's compilation of `Nat` to an efficient type. At run time, it is essentially a linked list. Alternatively, a subtype can be defined that allows Lean's fast `Nat` type to be used internally, as described [in the initial section on subtypes](functors-applicative-functors-and-monads.md#subtypes). At run time, the proof will be erased. Because the resulting structure has only a single data field, it is represented as that field, which means that this new representation of `Pos` is identical to that of `Nat`.

After proving the theorem `∀ {n k : Nat}, n ≠ 0 → k ≠ 0 → n + k ≠ 0`, define instances of `ToString`, and `Add` for this new representation of `Pos`. Then, define an instance of `Mul`, proving any necessary theorems along the way.

## Summary {#programs-proofs-summary}

### Tail Recursion {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Tail-Recursion}

Tail recursion is recursion in which the results of recursive calls are returned immediately, rather than being used in some other way. These recursive calls are called *tail calls*. Tail calls are interesting because they can be compiled to a jump instruction rather than a call instruction, and the current stack frame can be re-used instead of pushing a new frame. In other words, tail-recursive functions are actually loops.

A common way to make a recursive function faster is to rewrite it in accumulator-passing style. Instead of using the call stack to remember what is to be done with the result of a recursive call, an additional argument called an *accumulator* is used to collect this information. For example, an accumulator for a tail-recursive function that reverses a list contains the already-seen list entries, in reverse order.

In Lean, only self-tail-calls are optimized into loops. In other words, two functions that each end with a tail call to the other will not be optimized.

### Reference Counting and In-Place Updates {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Reference-Counting-and-In-Place-Updates}

Rather than using a tracing garbage collector, as is done in Java, C#, and most JavaScript implementations, Lean uses reference counting for memory management. This means that each value in memory contains a field that tracks how many other values refer to it, and the run-time system maintains these counts as references appear or disappear. Reference counting is also used in Python, PHP, and Swift.

When asked to allocate a fresh object, Lean's run-time system is able to recycle existing objects whose reference counts are falling to zero. Additionally, array operations such as `Array.set` and `Array.swap` will mutate an array if its reference count is one, rather than allocating a modified copy. If `Array.swap` holds the only reference to an array, then no other part of the program can tell that it was mutated rather than copied.

Writing efficient code in Lean requires the use of tail recursion and being careful to ensure that large arrays are used uniquely. While tail calls can be identified by inspecting the function's definition, understanding whether a value is referred to uniquely may require reading the whole program. The debugging helper `dbgTraceIfShared` can be used at key locations in the program to check that a value is not shared.

### Proving Programs Correct {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Proving-Programs-Correct}

Rewriting a program in accumulator-passing style, or making other transformations that make it run faster, can also make it more difficult to understand. It can be useful to keep the original version of the program that is more clearly correct, and then use it as an executable specification for the optimized version. While techniques such as unit testing work just as well in Lean as in any other language, Lean also enables the use of mathematical proofs that completely ensure that both versions of the function return the same result for *all possible* inputs.

Typically, proving that two functions are equal is done using function extensionality (the `funext` tactic), which is the principle that two functions are equal if they return the same values for every input. If the functions are recursive, then induction is usually a good way to prove that their outputs are the same. Usually, the recursive definition of the function will make recursive calls on one particular argument; this argument is a good choice for induction. In some cases, the induction hypothesis is not strong enough. Fixing this problem usually requires thought about how to construct a more general version of the theorem statement that provides induction hypotheses that are strong enough. In particular, to prove that a function is equivalent to an accumulator-passing version, a theorem statement that relates arbitrary initial accumulator values to the final result of the original function is needed.

### Safe Array Indices {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Safe-Array-Indices}

The type `Fin n` represents natural numbers that are strictly less than `n`. `Fin` is short for “finite”. As with subtypes, a `Fin n` is a structure that contains a `Nat` and a proof that this `Nat` is less than `n`. There are no values of type `Fin 0`.

If `arr` is an `Array α`, then `Fin arr.size` always contains a number that is a suitable index into `arr`.

Lean provides instances of most of the useful numeric type classes for `Fin`. The `OfNat` instances for `Fin` perform modular arithmetic rather than failing at compile time if the number provided is larger than the `Fin` can accept.

### Provisional Proofs {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Provisional-Proofs}

Sometimes, it can be useful to pretend that a statement is proved without actually doing the work of proving it. This can be useful when making sure that a proof of a statement would be suitable for some task, such as a rewrite in another proof, determining that an array access is safe, or showing that a recursive call is made on a smaller value than the original argument. It's very frustrating to spend time proving something, only to discover that some other proof would have been more useful.

The `sorry` tactic causes Lean to provisionally accept a statement as if it were a real proof. It can be seen as analogous to a stub method that throws a `NotImplementedException` in C#. Any proof that relies on `sorry` includes a warning in Lean.

Be careful! The `sorry` tactic can prove *any* statement, even false statements. Proving that `3 < 2` can cause an out-of-bounds array access to persist to runtime, unexpectedly crashing a program. Using `sorry` is convenient during development, but keeping it in the code is dangerous.

### Proving Termination {#Functional-Programming-in-Lean--Programming___-Proving___-and-Performance--Summary--Proving-Termination}

When a recursive function does not use structural recursion, Lean cannot automatically determine that it terminates. In these situations, the function could just be marked `partial`. However, it is also possible to provide a proof that the function terminates.

Partial functions have a key downside: they can't be unfolded during type checking or in proofs. This means that Lean's value as an interactive theorem prover can't be applied to them. Additionally, showing that a function that is expected to terminate actually always does terminate removes one more potential source of bugs.

The `termination_by` clause that's allowed at the end of a function can be used to specify the reason why a recursive function terminates. The clause maps the function's arguments to an expression that is expected to be smaller for each recursive call. Some examples of expressions that might decrease are the difference between a growing index into an array and the array's size, the length of a list that's cut in half at each recursive call, or a pair of lists, exactly one of which shrinks on each recursive call.

Lean contains proof automation that can automatically determine that some expressions shrink with each call, but many interesting programs will require manual proofs. These proofs can be provided with `have`, a version of `let` that's intended for locally providing proofs rather than values.

A good way to write recursive functions is to begin by declaring them `partial` and debugging them with testing until they return the right answers. Then, `partial` can be removed and replaced with a `termination_by` clause. Lean will place error highlights on each recursive call for which a proof is needed that contains the statement that needs to be proved. Each of these statements can be placed in a `have`, with the proof being `sorry`. If Lean accepts the program and it still passes its tests, the final step is to actually prove the theorems that enable Lean to accept it. This approach can prevent wasting time on proving that a buggy program terminates.
