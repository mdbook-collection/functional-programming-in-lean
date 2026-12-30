## Typographical Conventions {#typographical-conventions}

Code examples that are provided to Lean as *input* are formatted like this:

```lean
def add1 (n : Nat) : Nat := n + 1
```

```lean
#eval add1 7
```

The last line above (beginning with `#eval`) is a command that instructs Lean to calculate an answer. Lean's replies are formatted like this:

> **Output**
>
> ```text
> 8
> ```

Error messages returned by Lean are formatted like this:

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   "seven"
> has type
>   String
> but is expected to have type
>   Nat
> in the application
>   add1 "seven"
> ```

Warnings are formatted like this:

> **Lean Warning**
>
> ```text
> declaration uses `sorry`
> ```
