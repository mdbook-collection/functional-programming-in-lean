# Monad Transformers {#Functional-Programming-in-Lean--Monad-Transformers}

A monad is a way to encode some collection of side effects in a pure language. Different monads provide different effects, such as state and error handling. Many monads even provide useful effects that aren't available in most languages, such as nondeterministic searches, readers, and even continuations.

A typical application has a core set of easily testable functions written without monads paired with an outer wrapper that uses a monad to encode the necessary application logic. These monads are constructed from well-known components. For example:

- Mutable state is encoded with a function parameter and a return value that have the same type
- Error handling is encoded by having a return type that is similar to `Except`, with constructors for success and failure
- Logging is encoded by pairing the return value with the log

Writing each monad by hand is tedious, however, involving boilerplate definitions of the various type classes. Each of these components can also be extracted to a definition that modifies some other monad to add an additional effect. Such a definition is called a *monad transformer*. A concrete monad can be build from a collection of monad transformers, which enables much more code re-use.

## Combining IO and Reader {#io-reader}

One case where a reader monad can be useful is when there is some notion of the “current configuration” of the application that is passed through many recursive calls. An example of such a program is `tree`, which recursively prints the files in the current directory and its subdirectories, indicating their tree structure using characters. The version of `tree` in this chapter, called `doug` after the mighty Douglas Fir tree that adorns the west coast of North America, provides the option of Unicode box-drawing characters or their ASCII equivalents when indicating directory structure.

For example, the following commands create a directory structure and some empty files in a directory called `doug-demo`:

Running `doug` results in the following:

### Implementation {#reader-io-implementation}

Internally, `doug` passes a configuration value downwards as it recursively traverses the directory structure. This configuration contains two fields: `useASCII` determines whether to use Unicode box-drawing characters or ASCII vertical line and dash characters to indicate structure, and `currentPrefix` contains a string to prepend to each line of output. As the current directory deepens, the prefix string accumulates indicators of being in a directory. The configuration is a structure:

```lean
structure Config where
  useASCII : Bool := false
  currentPrefix : String := ""
```

This structure has default definitions for both fields. The default `Config` uses Unicode display with no prefix.

Users who invoke `doug` will need to be able to provide command-line arguments. The usage information is as follows:

```lean
def usage : String :=
  "Usage: doug [--ascii]
Options:
\t--ascii\tUse ASCII characters to display the directory structure"
```

Accordingly, a configuration can be constructed by examining a list of command-line arguments:

```lean
def configFromArgs : List String → Option Config
  | [] => some {} -- both fields default
  | ["--ascii"] => some {useASCII := true}
  | _ => none
```

The `main` function is a wrapper around an inner worker, called `dirTree`, that shows the contents of a directory using a configuration. Before calling `dirTree`, `main` is responsible for processing command-line arguments. It must also return the appropriate exit code to the operating system:

```lean
def main (args : List String) : IO UInt32 := do
  match configFromArgs args with
  | some config =>
    dirTree config (← IO.currentDir)
    pure 0
  | none =>
    IO.eprintln s!"Didn't understand argument(s) {" ".separate args}\n"
    IO.eprintln usage
    pure 1
```

`IO.eprintln` is a version of `IO.println` that outputs to standard error.

Not all paths should be shown in the directory tree. In particular, files named `.` or `..` should be skipped, as they are actually features used for navigation rather than files *per se*. Of those files that should be shown, there are two kinds: ordinary files and directories:

```lean
inductive Entry where
  | file : String → Entry
  | dir : String → Entry
```

To determine whether a file should be shown, along with which kind of entry it is, `doug` uses `toEntry`:

```lean
def toEntry (path : System.FilePath) : IO (Option Entry) := do
  match path.components.getLast? with
  | none => pure (some (.dir ""))
  | some "." | some ".." => pure none
  | some name =>
    pure (some (if (← path.isDir) then .dir name else .file name))
```

`System.FilePath.components` converts a path into a list of path components, splitting the name at directory separators. If there is no last component, then the path is the root directory. If the last component is a special navigation file (`.` or `..`), then the file should be excluded. Otherwise, directories and files are wrapped in the corresponding constructors.

Lean's logic has no way to know that directory trees are finite. Indeed, some systems allow the construction of circular directory structures. Thus, `dirTree` is declared `partial`:

```lean
partial def dirTree (cfg : Config) (path : System.FilePath) : IO Unit := do
  match ← toEntry path with
  | none => pure ()
  | some (.file name) => showFileName cfg name
  | some (.dir name) =>
    showDirName cfg name
    let contents ← path.readDir
    let newConfig := cfg.inDirectory
    doList (contents.qsort dirLT).toList fun d =>
      dirTree newConfig d.path
```

The call to `toEntry` is a [nested action](hello-world.md#nested-actions)—the parentheses are optional in positions where the arrow couldn't have any other meaning, such as `match`. When the filename doesn't correspond to an entry in the tree (e.g. because it is `..`), `dirTree` does nothing. When the filename points to an ordinary file, `dirTree` calls a helper to show it with the current configuration. When the filename points to a directory, it is shown with a helper, and then its contents are recursively shown in a new configuration in which the prefix has been extended to account for being in a new directory. The contents of the directory are sorted in order to make the output deterministic, compared according to `dirLT`.

```lean
def dirLT (e1 : IO.FS.DirEntry) (e2 : IO.FS.DirEntry) : Bool :=
  e1.fileName < e2.fileName
```

Showing the names of files and directories is achieved with `showFileName` and `showDirName`:

```lean
def showFileName (cfg : Config) (file : String) : IO Unit := do
  IO.println (cfg.fileName file)

def showDirName (cfg : Config) (dir : String) : IO Unit := do
  IO.println (cfg.dirName dir)
```

Both of these helpers delegate to functions on `Config` that take the ASCII vs Unicode setting into account:

```lean
def Config.preFile (cfg : Config) :=
  if cfg.useASCII then "|--" else "├──"

def Config.preDir (cfg : Config) :=
  if cfg.useASCII then "|  " else "│  "

def Config.fileName (cfg : Config) (file : String) : String :=
  s!"{cfg.currentPrefix}{cfg.preFile} {file}"

def Config.dirName (cfg : Config) (dir : String) : String :=
  s!"{cfg.currentPrefix}{cfg.preFile} {dir}/"
```

Similarly, `Config.inDirectory` extends the prefix with a directory marker:

```lean
def Config.inDirectory (cfg : Config) : Config :=
  {cfg with currentPrefix := cfg.preDir ++ " " ++ cfg.currentPrefix}
```

Iterating an IO action over a list of directory contents is achieved using `doList`. Because `doList` carries out all the actions in a list and does not base control-flow decisions on the values returned by any of the actions, the full power of `Monad` is not necessary, and it will work for any `Applicative`:

```lean
def doList [Applicative f] : List α → (α → f Unit) → f Unit
  | [], _ => pure ()
  | x :: xs, action =>
    action x *>
    doList xs action
```

### Using a Custom Monad {#reader-io-custom-monad}

While this implementation of `doug` works, manually passing the configuration around is verbose and error-prone. The type system will not catch it if the wrong configuration is passed downwards, for instance. A reader effect ensures that the same configuration is passed to all recursive calls, unless it is manually overridden, and it helps make the code less verbose.

To create a version of `IO` that is also a reader of `Config`, first define the type and its `Monad` instance, following the recipe from [the evaluator example](monads.md#custom-environments):

```lean
def ConfigIO (α : Type) : Type :=
  Config → IO α

instance : Monad ConfigIO where
  pure x := fun _ => pure x
  bind result next := fun cfg => do
    let v ← result cfg
    next v cfg
```

The difference between this `Monad` instance and the one for `Reader` is that this one uses `do`-notation in the `IO` monad as the body of the function that `bind` returns, rather than applying `next` directly to the value returned from `result`. Any `IO` effects performed by `result` must occur before `next` is invoked, which is ensured by the `IO` monad's `bind` operator. `ConfigIO` is not universe polymorphic because the underlying `IO` type is also not universe polymorphic.

Running a `ConfigIO` action involves transforming it into an `IO` action by providing it with a configuration:

```lean
def ConfigIO.run (action : ConfigIO α) (cfg : Config) : IO α :=
  action cfg
```

This function is not really necessary, as a caller could simply provide the configuration directly. However, naming the operation can make it easier to see which parts of the code are intended to run in which monad.

The next step is to define a means of accessing the current configuration as part of `ConfigIO`:

```lean
def currentConfig : ConfigIO Config :=
  fun cfg => pure cfg
```

This is just like `read` from [the evaluator example](monads.md#custom-environments), except it uses `IO`'s `pure` to return its value rather than doing so directly. Because entering a directory modifies the current configuration for the scope of a recursive call, it will be necessary to have a way to override a configuration:

```lean
def locally (change : Config → Config) (action : ConfigIO α) : ConfigIO α :=
  fun cfg => action (change cfg)
```

Much of the code used in `doug` has no need for configurations, and `doug` calls ordinary Lean `IO` actions from the standard library that certainly don't need a `Config`. Ordinary `IO` actions can be run using `runIO`, which ignores the configuration argument:

```lean
def runIO (action : IO α) : ConfigIO α :=
  fun _ => action
```

With these components, `showFileName` and `showDirName` can be updated to take their configuration arguments implicitly through the `ConfigIO` monad. They use [nested actions](hello-world.md#nested-actions) to retrieve the configuration, and `runIO` to actually execute the call to `IO.println`:

```lean
def showFileName (file : String) : ConfigIO Unit := do
  runIO (IO.println ((← currentConfig).fileName file))

def showDirName (dir : String) : ConfigIO Unit := do
  runIO (IO.println ((← currentConfig).dirName dir))
```

In the new version of `dirTree`, the calls to `toEntry` and `readDir` are wrapped in `runIO`. Additionally, instead of building a new configuration and then requiring the programmer to keep track of which one to pass to recursive calls, it uses `locally` to naturally delimit the modified configuration to only a small region of the program, in which it is the *only* valid configuration:

```lean
partial def dirTree (path : System.FilePath) : ConfigIO Unit := do
  match ← runIO (toEntry path) with
    | none => pure ()
    | some (.file name) => showFileName name
    | some (.dir name) =>
      showDirName name
      let contents ← runIO path.readDir
      locally (·.inDirectory)
        (doList (contents.qsort dirLT).toList fun d =>
          dirTree d.path)
```

The new version of `main` uses `ConfigIO.run` to invoke `dirTree` with the initial configuration:

```lean
def main (args : List String) : IO UInt32 := do
    match configFromArgs args with
    | some config =>
      (dirTree (← IO.currentDir)).run config
      pure 0
    | none =>
      IO.eprintln s!"Didn't understand argument(s) {" ".separate args}\n"
      IO.eprintln usage
      pure 1
```

This custom monad has a number of advantages over passing configurations manually:

1. It is easier to ensure that configurations are passed down unchanged, except when changes are desired
2. The concern of passing the configuration onwards is more clearly separated from the concern of printing directory contents
3. As the program grows, there will be more and more intermediate layers that do nothing with configurations except propagate them, and these layers don't need to be rewritten as the configuration logic changes

However, there are also some clear downsides:

1. As the program evolves and the monad requires more features, each of the basic operators such as `locally` and `currentConfig` will need to be updated
2. Wrapping ordinary `IO` actions in `runIO` is noisy and distracts from the flow of the program
3. Writing monads instances by hand is repetitive, and the technique for adding a reader effect to another monad is a design pattern that requires documentation and communication overhead

Using a technique called *monad transformers*, all of these downsides can be addressed. A monad transformer takes a monad as an argument and returns a new monad. Monad transformers consist of:

1. A definition of the transformer itself, which is typically a function from types to types
2. A `Monad` instance that assumes the inner type is already a monad
3. An operator to “lift” an action from the inner monad to the transformed monad, akin to `runIO`

### Adding a Reader to Any Monad {#ReaderT}

Adding a reader effect to `IO` was accomplished in `ConfigIO` by wrapping `IO α` in a function type. The Lean standard library contains a function that can do this to *any* polymorphic type, called `ReaderT`:

```lean
def ReaderT (ρ : Type u) (m : Type u → Type v) (α : Type u) :
    Type (max u v) :=
  ρ → m α
```

Its arguments are as follows:

- `ρ` is the environment that is accessible to the reader
- `m` is the monad that is being transformed, such as `IO`
- `α` is the type of values being returned by the monadic computation Both `α` and `ρ` are in the same universe because the operator that retrieves the environment in the monad will have type `m ρ`.

With `ReaderT`, `ConfigIO` becomes:

```lean
abbrev ConfigIO (α : Type) : Type := ReaderT Config IO α
```

It is an `abbrev` because `ReaderT` has many useful features defined in the standard library that a non-reducible definition would hide. Rather than taking responsibility for making these work directly for `ConfigIO`, it's easier to simply have `ConfigIO` behave identically to `ReaderT Config IO`.

The manually-written `currentConfig` obtained the environment out of the reader. This effect can be defined in a generic form for all uses of `ReaderT`, under the name `read`:

```lean
def read [Monad m] : ReaderT ρ m ρ :=
   fun env => pure env
```

However, not every monad that provides a reader effect is built with `ReaderT`. The type class `MonadReader` allows any monad to provide a `read` operator:

```lean
class MonadReader (ρ : outParam (Type u)) (m : Type u → Type v) :
    Type (max (u + 1) v) where
  read : m ρ

instance [Monad m] : MonadReader ρ (ReaderT ρ m) where
  read := fun env => pure env

export MonadReader (read)
```

The type `ρ` is an output parameter because any given monad typically only provides a single type of environment through a reader, so automatically selecting it when the monad is known makes programs more convenient to write.

The `Monad` instance for `ReaderT` is essentially the same as the `Monad` instance for `ConfigIO`, except `IO` has been replaced by some arbitrary monad argument `m`:

```lean
instance [Monad m] : Monad (ReaderT ρ m) where
  pure x := fun _ => pure x
  bind result next := fun env => do
    let v ← result env
    next v env
```

The next step is to eliminate uses of `runIO`. When Lean encounters a mismatch in monad types, it automatically attempts to use a type class called `MonadLift` to transform the actual monad into the expected monad. This process is similar to the use of coercions. `MonadLift` is defined as follows:

```lean
class MonadLift (m : Type u → Type v) (n : Type u → Type w) where
  monadLift : {α : Type u} → m α → n α
```

The method `monadLift` translates from the monad `m` to the monad `n`. The process is called “lifting” because it takes an action in the embedded monad and makes it into an action in the surrounding monad. In this case, it will be used to “lift” from `IO` to `ReaderT Config IO`, though the instance works for *any* inner monad `m`:

```lean
instance : MonadLift m (ReaderT ρ m) where
  monadLift action := fun _ => action
```

The implementation of `monadLift` is very similar to that of `runIO`. Indeed, it is enough to define `showFileName` and `showDirName` without using `runIO`:

```lean
def showFileName (file : String) : ConfigIO Unit := do
  IO.println s!"{(← read).currentPrefix} {file}"

def showDirName (dir : String) : ConfigIO Unit := do
  IO.println s!"{(← read).currentPrefix} {dir}/"
```

One final operation from the original `ConfigIO` remains to be translated to a use of `ReaderT`: `locally`. The definition can be translated directly to `ReaderT`, but the Lean standard library provides a more general version. The standard version is called `withReader`, and it is part of a type class called `MonadWithReader`:

```lean
class MonadWithReader (ρ : outParam (Type u)) (m : Type u → Type v) where
  withReader {α : Type u} : (ρ → ρ) → m α → m α
```

Just as in `MonadReader`, the environment `ρ` is an `outParam`. The `withReader` operation is exported, so that it doesn't need to be written with the type class name before it:

```lean
export MonadWithReader (withReader)
```

The instance for `ReaderT` is essentially the same as the definition of `locally`:

```lean
instance : MonadWithReader ρ (ReaderT ρ m) where
  withReader change action :=
    fun cfg => action (change cfg)
```

With these definitions in place, the new version of `dirTree` can be written:

```lean
partial def dirTree (path : System.FilePath) : ConfigIO Unit := do
  match ← toEntry path with
    | none => pure ()
    | some (.file name) => showFileName name
    | some (.dir name) =>
      showDirName name
      let contents ← path.readDir
      withReader (·.inDirectory)
        (doList (contents.qsort dirLT).toList fun d =>
          dirTree d.path)
```

Aside from replacing `locally` with `withReader`, it is the same as before.

Replacing the custom `ConfigIO` type with `ReaderT` did not save a large number of lines of code in this section. However, rewriting the code using components from the standard library does have long-term benefits. First, readers who know about `ReaderT` don't need to take time to understand the `Monad` instance for `ConfigIO`, working backwards to the meaning of monad itself. Instead, they can be confident in their initial understanding. Next, adding further effects to the monad (such as a state effect to count the files in each directory and display a count at the end) requires far fewer changes to the code, because the monad transformers and `MonadLift` instances provided in the library work well together. Finally, using a set of type classes included in the standard library, polymorphic code can be written in such a way that it can work with a variety of monads without having to care about details like the order in which the monad transformers were applied. Just as some functions work in any monad, others can work in any monad that provides a certain type of state, or a certain type of exceptions, without having to specifically describe the *way* in which a particular concrete monad provides the state or exceptions.

### Exercises {#reader-io-exercises}

#### Controlling the Display of Dotfiles {#Functional-Programming-in-Lean--Monad-Transformers--Combining-IO-and-Reader--Exercises--Controlling-the-Display-of-Dotfiles}

Files whose names begin with a dot character (`'.'`) typically represent files that should usually be hidden, such as source-control metadata and configuration files. Modify `doug` with an option to show or hide filenames that begin with a dot. This option should be controlled with a `-a` command-line option.

#### Starting Directory as Argument {#Functional-Programming-in-Lean--Monad-Transformers--Combining-IO-and-Reader--Exercises--Starting-Directory-as-Argument}

Modify `doug` so that it takes a starting directory as an additional command-line argument.

## A Monad Construction Kit {#Functional-Programming-in-Lean--Monad-Transformers--A-Monad-Construction-Kit}

`ReaderT` is far from the only useful monad transformer. This section describes a number of additional transformers. Each monad transformer consists of the following:

1. A definition or datatype `T` that takes a monad as an argument. It should have a type like `(Type u → Type v) → Type u → Type v`, though it may accept additional arguments prior to the monad.
2. A `Monad` instance for `T m` that relies on an instance of `Monad m`. This enables the transformed monad to be used as a monad.
3. A `MonadLift` instance that translates actions of type `m α` into actions of type `T m α`, for arbitrary monads `m`. This enables actions from the underlying monad to be used in the transformed monad.

Furthermore, the `Monad` instance for the transformer should obey the contract for `Monad`, at least if the underlying `Monad` instance does. In addition, `monadLift (pure x : m α)` should be equivalent to `pure x` in the transformed monad, and `monadLift` should distribute over `bind` so that `monadLift (x >>= f : m α)` is the same as `(monadLift x : m α) >>= fun y => monadLift (f y)`.

Many monad transformers additionally define type classes in the style of `MonadReader` that describe the actual effects available in the monad. This can provide more flexibility: it allows programs to be written that rely only on an interface, and don't constrain the underlying monad to be implemented by a given transformer. The type classes are a way for programs to express their requirements, and monad transformers are a convenient way to meet these requirements.

### Failure with `OptionT` {#OptionT}

Failure, represented by the `Option` monad, and exceptions, represented by the `Except` monad, both have corresponding transformers. In the case of `Option`, failure can be added to a monad by having it contain values of type `Option α` where it would otherwise contain values of type `α`. For example, `IO (Option α)` represents `IO` actions that don't always return a value of type `α`. This suggests the definition of the monad transformer `OptionT`:

```lean
def OptionT (m : Type u → Type v) (α : Type u) : Type v :=
  m (Option α)
```

As an example of `OptionT` in action, consider a program that asks the user questions. The function `getSomeInput` asks for a line of input and removes whitespace from both ends. If the resulting trimmed input is non-empty, then it is returned, but the function fails if there are no non-whitespace characters:

```lean
def getSomeInput : OptionT IO String := do
  let input ← (← IO.getStdin).getLine
  let trimmed := input.trimAscii
  if trimmed.isEmpty then
    failure
  else pure trimmed.copy
```

This particular application tracks users with their name and their favorite species of beetle:

```lean
structure UserInfo where
  name : String
  favoriteBeetle : String
```

Asking the user for input is no more verbose than a function that uses only `IO` would be:

```lean
def getUserInfo : OptionT IO UserInfo := do
  IO.println "What is your name?"
  let name ← getSomeInput
  IO.println "What is your favorite species of beetle?"
  let beetle ← getSomeInput
  pure ⟨name, beetle⟩
```

However, because the function runs in an `OptionT IO` context rather than just in `IO`, failure in the first call to `getSomeInput` causes the whole `getUserInfo` to fail, with control never reaching the question about beetles. The main function, `interact`, invokes `getUserInfo` in a purely `IO` context, which allows it to check whether the call succeeded or failed by matching on the inner `Option`:

```lean
def interact : IO Unit := do
  match ← getUserInfo with
  | none =>
    IO.eprintln "Missing info"
  | some ⟨name, beetle⟩ =>
    IO.println s!"Hello {name}, whose favorite beetle is {beetle}."
```

#### The Monad Instance {#OptionT-monad-instance}

Writing the monad instance reveals a difficulty. Based on the types, `pure` should use `pure` from the underlying monad `m` together with `some`. Just as `bind` for `Option` branches on the first argument, propagating `none`, `bind` for `OptionT` should run the monadic action that makes up the first argument, branch on the result, and then propagate `none`. Following this sketch yields the following definition, which Lean does not accept:

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := pure (some x)
  bind action next := do
    match (← action) with
    | none => pure none
    | some v => next v
```

The error message shows a cryptic type mismatch:

> **Lean Error**
>
> ```text
> Application type mismatch: The argument
>   some x
> has type
>   Option α✝
> but is expected to have type
>   α✝
> in the application
>   pure (some x)
> ```

The problem here is that Lean is selecting the wrong `Monad` instance for the surrounding use of `pure`. Similar errors occur for the definition of `bind`. One solution is to use type annotations to guide Lean to the correct `Monad` instance:

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := (pure (some x) : m (Option _))
  bind action next := (do
    match (← action) with
    | none => pure none
    | some v => next v : m (Option _))
```

While this solution works, it is inelegant and the code becomes a bit noisy.

An alternative solution is to define functions whose type signatures guide Lean to the correct instances. In fact, `OptionT` could have been defined as a structure:

```lean
structure OptionT (m : Type u → Type v) (α : Type u) : Type v where
  run : m (Option α)
```

This would solve the problem, because the constructor `OptionT.mk` and the field accessor `OptionT.run` would guide type class inference to the correct instances. The downside to doing this is that the resulting code is more complicated, and these structures can make it more difficult to read proofs. The best of both worlds can be achieved by defining functions that serve the same role as the constructor `OptionT.mk` and the field `OptionT.run`, but that work with the direct definition:

```lean
def OptionT.mk (x : m (Option α)) : OptionT m α := x

def OptionT.run (x : OptionT m α) : m (Option α) := x
```

Both functions return their inputs unchanged, but they indicate the boundary between code that is intended to present the interface of `OptionT` and code that is intended to present the interface of the underlying monad `m`. Using these helpers, the `Monad` instance becomes more readable:

```lean
instance [Monad m] : Monad (OptionT m) where
  pure x := OptionT.mk (pure (some x))
  bind action next := OptionT.mk do
    match ← action with
    | none => pure none
    | some v => next v
```

Here, the use of `OptionT.mk` indicates that its arguments should be considered as code that uses the interface of `m`, which allows Lean to select the correct `Monad` instances.

After defining the monad instance, it's a good idea to check that the monad contract is satisfied. The first step is to show that `bind (pure v) f` is the same as `f v`. Here's the steps:

```lean
bind (pure v) f
```

Unfolding the definitions of `bind` and `pure`

```lean

OptionT.mk do
  match ← pure (some v) with
  | none => pure none
  | some x => f x
```

Desugaring nested action syntax

```lean

OptionT.mk do
  let y ← pure (some v)
  match y with
  | none => pure none
  | some x => f x
```

Desugaring `do`-notation

```lean

OptionT.mk
  (pure (some v) >>= fun y =>
    match y with
    | none => pure none
    | some x => f x)
```

Using the first monad rule for `m`

```lean

OptionT.mk
  (match some v with
   | none => pure none
   | some x => f x)
```

Reduce `match`

```lean

OptionT.mk (f v)
```

Definition of `OptionT.mk`

```lean

f v
```

The second rule states that `bind w pure` is the same as `w`. To demonstrate this, unfold the definitions of `bind` and `pure`, yielding:

```lean
OptionT.mk do
    match ← w with
    | none => pure none
    | some v => pure (some v)
```

In this pattern match, the result of both cases is the same as the pattern being matched, just with `pure` around it. In other words, it is equivalent to `w >>= fun y => pure y`, which is an instance of `m`'s second monad rule.

The final rule states that `bind (bind v f) g`  is the same as `bind v (fun x => bind (f x) g)`. It can be checked in the same way, by expanding the definitions of `bind` and `pure` and then delegating to the underlying monad `m`.

#### An `Alternative` Instance {#OptionT-Alternative-instance}

One convenient way to use `OptionT` is through the `Alternative` type class. Successful return is already indicated by `pure`, and the `failure` and `orElse` methods of `Alternative` provide a way to write a program that returns the first successful result from a number of subprograms:

```lean
instance [Monad m] : Alternative (OptionT m) where
  failure := OptionT.mk (pure none)
  orElse x y := OptionT.mk do
    match ← x with
    | some result => pure (some result)
    | none => y ()
```

#### Lifting {#OptionT-lifting}

Lifting an action from `m` to `OptionT m` only requires wrapping `some` around the result of the computation:

```lean
instance [Monad m] : MonadLift m (OptionT m) where
  monadLift action := OptionT.mk do
    pure (some (← action))
```

### Exceptions {#exceptions}

The monad transformer version of `Except` is very similar to the monad transformer version of `Option`. Adding exceptions of type `ε` to some monadic action of type `m`` ``α` can be accomplished by adding exceptions to `α`, yielding type `m (Except ε α)`:

```lean
def ExceptT (ε : Type u) (m : Type u → Type v) (α : Type u) : Type v :=
  m (Except ε α)
```

`OptionT` provides `OptionT.mk` and `OptionT.run` functions to guide the type checker towards the correct `Monad` instances. This trick is also useful for `ExceptT`:

```lean
def ExceptT.mk {ε α : Type u} (x : m (Except ε α)) : ExceptT ε m α := x

def ExceptT.run {ε α : Type u} (x : ExceptT ε m α) : m (Except ε α) := x
```

The `Monad` instance for `ExceptT` is also very similar to the instance for `OptionT`. The only difference is that it propagates a specific error value, rather than `none`:

```lean
instance {ε : Type u} {m : Type u → Type v} [Monad m] :
    Monad (ExceptT ε m) where
  pure x := ExceptT.mk (pure (Except.ok x))
  bind result next := ExceptT.mk do
    match ← result with
    | .error e => pure (.error e)
    | .ok x => next x
```

The type signatures of `ExceptT.mk` and `ExceptT.run` contain a subtle detail: they annotate the universe levels of `α` and `ε` explicitly. If they are not explicitly annotated, then Lean generates a more general type signature in which they have distinct polymorphic universe variables. However, the definition of `ExceptT` expects them to be in the same universe, because they can both be provided as arguments to `m`. This can lead to a problem in the `Monad` instance where the universe level solver fails to find a working solution:

```lean
def ExceptT.mk (x : m (Except ε α)) : ExceptT ε m α := x
```

```lean
instance {ε : Type u} {m : Type u → Type v} [Monad m] :
    Monad (ExceptT ε m) where
  pure x := ExceptT.mk (pure (Except.ok x))
  bind result next := ExceptT.mk do
    match (← result) with
    | .error e => pure (.error e)
    | .ok x => next x
```

> **Lean Error**
>
> ```text
> stuck at solving universe constraint
>   max ?u.26 ?u.27 =?= u
> while trying to unify
>   ExceptT ε m β✝ : Type v
> with
>   ExceptT.{max ?u.27 ?u.26, v} ε m β✝ : Type v
> ```

This kind of error message is typically caused by underconstrained universe variables. Diagnosing it can be tricky, but a good first step is to look for reused universe variables in some definitions that are not reused in others.

Unlike `Option`, the `Except` datatype is typically not used as a data structure. It is always used as a control structure with its `Monad` instance. This means that it is reasonable to lift `Except ε` actions into `ExceptT ε m`, as well as actions from the underlying monad `m`. Lifting `Except` actions into `ExceptT` actions is done by wrapping them in `m`'s `pure`, because an action that only has exception effects cannot have any effects from the monad `m`:

```lean
instance [Monad m] : MonadLift (Except ε) (ExceptT ε m) where
  monadLift action := ExceptT.mk (pure action)
```

Because actions from `m` do not have any exceptions in them, their value should be wrapped in `Except.ok`. This can be accomplished using the fact that `Functor` is a superclass of `Monad`, so applying a function to the result of any monadic computation can be accomplished using `Functor.map`:

```lean
instance [Monad m] : MonadLift m (ExceptT ε m) where
  monadLift action := ExceptT.mk (.ok <$> action)
```

#### Type Classes for Exceptions {#exceptions-type-classes}

Exception handling fundamentally consists of two operations: the ability to throw exceptions, and the ability to recover from them. Thus far, this has been accomplished using the constructors of `Except` and pattern matching, respectively. However, this ties a program that uses exceptions to one specific encoding of the exception handling effect. Using a type class to capture these operations allows a program that uses exceptions to be used in *any* monad that supports throwing and catching.

Throwing an exception should take an exception as an argument, and it should be allowed in any context where a monadic action is requested. The “any context” part of the specification can be written as a type by writing `m α`—because there's no way to produce a value of any arbitrary type, the `throw` operation must be doing something that causes control to leave that part of the program. Catching an exception should accept any monadic action together with a handler, and the handler should explain how to get back to the action's type from an exception:

```lean
class MonadExcept (ε : outParam (Type u)) (m : Type v → Type w) where
  throw : ε → m α
  tryCatch : m α → (ε → m α) → m α
```

The universe levels on `MonadExcept` differ from those of `ExceptT`. In `ExceptT`, both `ε` and `α` have the same level, while `MonadExcept` imposes no such limitation. This is because `MonadExcept` never places an exception value inside of `m`. The most general universe signature recognizes the fact that `ε` and `α` are completely independent in this definition. Being more general means that the type class can be instantiated for a wider variety of types.

An example program that uses `MonadExcept` is a simple division service. The program is divided into two parts: a frontend that supplies a user interface based on strings that handles errors, and a backend that actually does the division. Both the frontend and the backend can throw exceptions, the former for ill-formed input and the latter for division by zero errors. The exceptions are an inductive type:

```lean
inductive Err where
  | divByZero
  | notANumber : String → Err
```

The backend checks for zero, and divides if it can:

```lean
def divBackend [Monad m] [MonadExcept Err m] (n k : Int) : m Int :=
  if k == 0 then
    throw .divByZero
  else pure (n / k)
```

The frontend's helper `asNumber` throws an exception if the string it is passed is not a number. The overall frontend converts its inputs to `Int`s and calls the backend, handling exceptions by returning a friendly string error:

```lean
def asNumber [Monad m] [MonadExcept Err m] (s : String) : m Int :=
  match s.toInt? with
  | none => throw (.notANumber s)
  | some i => pure i
```

```lean
def divFrontend [Monad m] [MonadExcept Err m] (n k : String) : m String :=
  tryCatch (do pure (toString (← divBackend (← asNumber n) (← asNumber k))))
    fun
      | .divByZero => pure "Division by zero!"
      | .notANumber s => pure s!"Not a number: \"{s}\""
```

Throwing and catching exceptions is common enough that Lean provides a special syntax for using `MonadExcept`. Just as `+` is short for `HAdd.hAdd`, `try` and `catch` can be used as shorthand for the `tryCatch` method:

```lean
def divFrontend [Monad m] [MonadExcept Err m] (n k : String) : m String :=
  try
    pure (toString (← divBackend (← asNumber n) (← asNumber k)))
  catch
    | .divByZero => pure "Division by zero!"
    | .notANumber s => pure s!"Not a number: \"{s}\""
```

In addition to `Except` and `ExceptT`, there are useful `MonadExcept` instances for other types that may not seem like exceptions at first glance. For example, failure due to `Option` can be seen as throwing an exception that contains no data whatsoever, so there is an instance of `MonadExcept Unit Option` that allows `try`` ...``catch`` ...` syntax to be used with `Option`.

### State {#state-monad}

A simulation of mutable state is added to a monad by having monadic actions accept a starting state as an argument and return a final state together with their result. The bind operator for a state monad provides the final state of one action as an argument to the next action, threading the state through the program. This pattern can also be expressed as a monad transformer:

```lean
def StateT (σ : Type u)
    (m : Type u → Type v) (α : Type u) : Type (max u v) :=
  σ → m (α × σ)
```

Once again, the monad instance is very similar to that for `State`. The only difference is that the input and output states are passed around and returned in the underlying monad, rather than with pure code:

```lean
instance [Monad m] : Monad (StateT σ m) where
  pure x := fun s => pure (x, s)
  bind result next := fun s => do
    let (v, s') ← result s
    next v s'
```

The corresponding type class has `get` and `set` methods. One downside of `get` and `set` is that it becomes too easy to `set` the wrong state when updating it. This is because retrieving the state, updating it, and saving the updated state is a natural way to write some programs. For example, the following program counts the number of diacritic-free English vowels and consonants in a string of letters:

```lean
structure LetterCounts where
  vowels : Nat
  consonants : Nat
deriving Repr

inductive Err where
  | notALetter : Char → Err
deriving Repr

def vowels :=
  let lowerVowels := "aeiuoy"
  lowerVowels ++ lowerVowels.map (·.toUpper)

def consonants :=
  let lowerConsonants := "bcdfghjklmnpqrstvwxz"
  lowerConsonants ++ lowerConsonants.map (·.toUpper )

def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      let st ← get
      let st' ←
        if c.isAlpha then
          if vowels.contains c then
            pure {st with vowels := st.vowels + 1}
          else if consonants.contains c then
            pure {st with consonants := st.consonants + 1}
          else -- modified or non-English letter
            pure st
        else throw (.notALetter c)
      set st'
      loop cs
  loop str.toList
```

It would be very easy to write `set st` instead of `set st'`. In a large program, this kind of mistake can lead to difficult-to-diagnose bugs.

While using a nested action for the call to `get` would solve this problem, it can't solve all such problems. For example, a function might update a field on a structure based on the values of two other fields. This would require two separate nested-action calls to `get`. Because the Lean compiler contains optimizations that are only effective when there is a single reference to a value, duplicating the references to the state might lead to code that is significantly slower. Both the potential performance problem and the potential bug can be worked around by using `modify`, which transforms the state using a function:

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

The type class contains a function akin to `modify` called `modifyGet`, which allows the function to both compute a return value and transform an old state in a single step. The function returns a pair in which the first element is the return value, and the second element is the new state; `modify` just adds the constructor of `Unit` to the pair used in `modifyGet`:

```lean
def modify [MonadState σ m] (f : σ → σ) : m Unit :=
  modifyGet fun s => ((), f s)
```

The definition of `MonadState` is as follows:

```lean
class MonadState (σ : outParam (Type u)) (m : Type u → Type v) :
    Type (max (u+1) v) where
  get : m σ
  set : σ → m PUnit
  modifyGet : (σ → α × σ) → m α
```

`PUnit` is a version of the `Unit` type that is universe-polymorphic to allow it to be in `Type u` instead of `Type`. While it would be possible to provide a default implementation of `modifyGet` in terms of `get` and `set`, it would not admit the optimizations that make `modifyGet` useful in the first place, rendering the method useless.

### `Of` Classes and `The` Functions {#of-and-the}

Thus far, each monad type class that takes extra information, like the type of exceptions for `MonadExcept` or the type of the state for `MonadState`, has this type of extra information as an output parameter. For simple programs, this is generally convenient, because a monad that combines one use each of `StateT`, `ReaderT`, and `ExceptT` has only a single state type, environment type, and exception type. As monads grow in complexity, however, they may involve multiple states or errors types. In this case, the use of an output parameter makes it impossible to target both states in the same `do`-block.

For these cases, there are additional type classes in which the extra information is not an output parameter. These versions of the type classes use the word `Of` in the name. For example, `MonadStateOf` is like `MonadState`, but without an `outParam` modifier.

Instead of an `outParam`, these classes use a `semiOutParam` for their respective state, environment, or exception types. Like an `outParam`, a `semiOutParam` is not required be known before Lean begins the process of searching for an instance. However, there is an important difference: `outParam`s are ignored during the search for an instance, and as a result they are truly outputs. If an `outParam` is known prior to the search, then Lean merely checks that the result of the search is the same as what was known. On the other hand, a `semiOutParam` that is known prior to the start of the search can be used to narrow down candidates, just like an input parameter.

When a state monad's state type is an `outParam`, then each monad can have at most one type of state. This is convenient, because it improves type inference: the state type can be inferred in more circumstances. This is also inconvenient, because a monad built from multiple uses of `StateT` cannot provide a useful `MonadState` instance. Using `MonadStateOf`, however, causes Lean to take the state type into account when it is available to select which instance to use, so one monad may provide multiple types of state. The downside of this is that the resulting instance may not be the one that was intended when the state type has not been specified explicitly enough, which can lead to confusing error messages.

Similarly, there are versions of the type class methods that accept the type of the extra information as an *explicit*, rather than implicit, argument. For `MonadStateOf`, there are `getThe` with type

```lean
(σ : Type u) → {m : Type u → Type v} → [MonadStateOf σ m] → m σ
```

and `modifyThe` with type

```lean
(σ : Type u) → {m : Type u → Type v} → [MonadStateOf σ m] → (σ → σ) → m PUnit
```

There is no `setThe` because the type of the new state is enough to decide which surrounding state monad transformer to use.

In the Lean standard library, there are instances of the non-`Of` versions of the classes defined in terms of the instances of the versions with `Of`. In other words, implementing the `Of` version yields implementations of both. It's generally a good idea to implement the `Of` version, and then start writing programs using the non-`Of` versions of the class, transitioning to the `Of` version if the output parameter becomes inconvenient.

### Transformers and `Id` {#transformers-and-Id}

The identity monad `Id` is the monad that has no effects whatsoever, to be used in contexts that expect a monad for some reason but where none is actually necessary. Another use of `Id` is to serve as the bottom of a stack of monad transformers. For instance, `StateT σ Id` works just like `State σ`.

### Exercises {#monad-transformer-exercises}

#### Monad Contract {#Functional-Programming-in-Lean--Monad-Transformers--A-Monad-Construction-Kit--Exercises--Monad-Contract}

Using pencil and paper, check that the rules of the monad transformer contract are satisfied for each monad transformer in this section.

#### Logging Transformer {#Functional-Programming-in-Lean--Monad-Transformers--A-Monad-Construction-Kit--Exercises--Logging-Transformer}

Define a monad transformer version of `WithLog`. Also define the corresponding type class `MonadWithLog`, and write a program that combines logging and exceptions.

#### Counting Files {#Functional-Programming-in-Lean--Monad-Transformers--A-Monad-Construction-Kit--Exercises--Counting-Files}

Modify `doug`'s monad with `StateT` such that it counts the number of directories and files seen. At the end of execution, it should display a report like:

```text
  Viewed 38 files in 5 directories.

```

## Ordering Monad Transformers {#monad-transformer-order}

When composing a monad from a stack of monad transformers, it's important to be aware that the order in which the monad transformers are layered matters. Different orderings of the same set of transformers result in different monads.

This version of `countLetters` is just like the previous version, except it uses type classes to describe the set of available effects instead of providing a concrete monad:

```lean
def countLetters [Monad m] [MonadState LetterCounts m] [MonadExcept Err m]
    (str : String) : m Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

The state and exception monad transformers can be combined in two different orders, each resulting in a monad that has instances of both type classes:

```lean
abbrev M1 := StateT LetterCounts (ExceptT Err Id)
abbrev M2 := ExceptT Err (StateT LetterCounts Id)
```

When run on input for which the program does not throw an exception, both monads yield similar results:

```lean
#eval countLetters (m := M1) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 3 })
> ```

```lean
#eval countLetters (m := M2) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 2, consonants := 3 })
> ```

However, there is a subtle difference between these return values. In the case of `M1`, the outermost constructor is `Except.ok`, and it contains a pair of the unit constructor with the final state. In the case of `M2`, the outermost constructor is the pair, which contains `Except.ok` applied only to the unit constructor. The final state is outside of `Except.ok`. In both cases, the program returns the counts of vowels and consonants.

On the other hand, only one monad yields a count of vowels and consonants when the string causes an exception to be thrown. Using `M1`, only an exception value is returned:

```lean
#eval countLetters (m := M1) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.error (StEx.Err.notALetter '!')
> ```

Using `M2`, the exception value is paired with the state as it was at the time that the exception was thrown:

```lean
#eval countLetters (m := M2) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.error (StEx.Err.notALetter '!'), { vowels := 2, consonants := 3 })
> ```

It might be tempting to think that `M2` is superior to `M1` because it provides more information that might be useful when debugging. The same program might compute *different* answers in `M1` than it does in `M2`, and there's no principled reason to say that one of these answers is necessarily better than the other. This can be seen by adding a step to the program that handles exceptions:

```lean
def countWithFallback
    [Monad m] [MonadState LetterCounts m] [MonadExcept Err m]
    (str : String) : m Unit :=
  try
    countLetters str
  catch _ =>
    countLetters "Fallback"
```

This program always succeeds, but it might succeed with different results. If no exception is thrown, then the results are the same as `countLetters`:

```lean
#eval countWithFallback (m := M1) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 3 })
> ```

```lean
#eval countWithFallback (m := M2) "hello" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 2, consonants := 3 })
> ```

However, if the exception is thrown and caught, then the final states are very different. With `M1`, the final state contains only the letter counts from `"Fallback"`:

```lean
#eval countWithFallback (m := M1) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> Except.ok ((), { vowels := 2, consonants := 6 })
> ```

With `M2`, the final state contains letter counts from both `"hello!"` and from `"Fallback"`, as one would expect in an imperative language:

```lean
#eval countWithFallback (m := M2) "hello!" ⟨0, 0⟩
```

> **Output**
>
> ```text
> (Except.ok (), { vowels := 4, consonants := 9 })
> ```

In `M1`, throwing an exception “rolls back” the state to where the exception was caught. In `M2`, modifications to the state persist across the throwing and catching of exceptions. This difference can be seen by unfolding the definitions of `M1` and `M2`. `M1 α` unfolds to `LetterCounts → Except Err (α × LetterCounts)`, and `M2 α` unfolds to `LetterCounts → Except Err α × LetterCounts`. That is to say, `M1 α` describes functions that take an initial letter count, returning either an error or an `α` paired with updated counts. When an exception is thrown in `M1`, there is no final state. `M2 α` describes functions that take an initial letter count and return a new letter count paired with either an error or an `α`. When an exception is thrown in `M2`, it is accompanied by a state.

### Commuting Monads {#commuting-monads}

In the jargon of functional programming, two monad transformers are said to *commute* if they can be re-ordered without the meaning of the program changing. The fact that the result of the program can differ when `StateT` and `ExceptT` are reordered means that state and exceptions do not commute. In general, monad transformers should not be expected to commute.

Even though not all monad transformers commute, some do. For example, two uses of `StateT` can be re-ordered. Expanding the definitions in `StateT σ (StateT σ' Id) α` yields the type `σ → σ' → ((α × σ) × σ')`, and `StateT σ' (StateT σ Id) α` yields `σ' → σ → ((α × σ') × σ)`. In other words, the differences between them are that they nest the `σ` and `σ'` types in different places in the return type, and they accept their arguments in a different order. Any client code will still need to provide the same inputs, and it will still receive the same outputs.

Most programming languages that have both mutable state and exceptions work like `M2`. In those languages, state that *should* be rolled back when an exception is thrown is difficult to express, and it usually needs to be simulated in a manner that looks much like the passing of explicit state values in `M1`. Monad transformers grant the freedom to choose an interpretation of effect ordering that works for the problem at hand, with both choices being equally easy to program with. However, they also require care to be taken in the choice of ordering of transformers. With great expressive power comes the responsibility to check that what's being expressed is what is intended, and the type signature of `countWithFallback` is probably more polymorphic than it should be.

### Exercises {#monad-transformer-order-exercises}

- Check that `ReaderT` and `StateT` commute by expanding their definitions and reasoning about the resulting types.
- Do `ReaderT` and `ExceptT` commute? Check your answer by expanding their definitions and reasoning about the resulting types.
- Construct a monad transformer `ManyT` based on the definition of `Many`, with a suitable `Alternative` instance. Check that it satisfies the `Monad` contract.
- Does `ManyT` commute with `StateT`? If so, check your answer by expanding definitions and reasoning about the resulting types. If not, write a program in `ManyT (StateT σ Id)` and a program in `StateT σ (ManyT Id)`. Each program should be one that makes more sense for the given ordering of monad transformers.

## More do Features {#more-do-features}

Lean's `do`-notation provides a syntax for writing programs with monads that resembles imperative programming languages. In addition to providing a convenient syntax for programs with monads, `do`-notation provides syntax for using certain monad transformers.

### Single-Branched `if` {#single-branched-if}

When working in a monad, a common pattern is to carry out a side effect only if some condition is true. For instance, `countLetters` contains a check for vowels or consonants, and letters that are neither have no effect on the state. This is captured by having the `else` branch evaluate to `pure ()`, which has no effects:

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
        else -- modified or non-English letter
          pure ()
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

When an `if` is a statement in a `do`-block, rather than being an expression, then `else pure ()` can simply be omitted, and Lean inserts it automatically. The following definition of `countLetters` is completely equivalent:

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  let rec loop (chars : List Char) := do
    match chars with
    | [] => pure ()
    | c :: cs =>
      if c.isAlpha then
        if vowels.contains c then
          modify fun st => {st with vowels := st.vowels + 1}
        else if consonants.contains c then
          modify fun st => {st with consonants := st.consonants + 1}
      else throw (.notALetter c)
      loop cs
  loop str.toList
```

A program that uses a state monad to count the entries in a list that satisfy some monadic check can be written as follows:

```lean
def count [Monad m] [MonadState Nat m] (p : α → m Bool) : List α → m Unit
  | [] => pure ()
  | x :: xs => do
    if ← p x then
      modify (· + 1)
    count p xs
```

Similarly, `if not E1 then STMT...` can instead be written `unless E1 do STMT...`. The converse of `count` that counts entries that don't satisfy the monadic check can be written by replacing `if` with `unless`:

```lean
def countNot [Monad m] [MonadState Nat m] (p : α → m Bool) : List α → m Unit
  | [] => pure ()
  | x :: xs => do
    unless ← p x do
      modify (· + 1)
    countNot p xs
```

Understanding single-branched `if` and `unless` does not require thinking about monad transformers. They simply replace the missing branch with `pure ()`. The remaining extensions in this section, however, require Lean to automatically rewrite the `do`-block to add a local transformer on top of the monad that the `do`-block is written in.

### Early Return {#early-return}

The standard library contains a function `List.find?` that returns the first entry in a list that satisfies some check. A simple implementation that doesn't make use of the fact that `Option` is a monad loops over the list using a recursive function, with an `if` to stop the loop when the desired entry is found:

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => none
  | x :: xs =>
    if p x then
      some x
    else
      find? p xs
```

Imperative languages typically sport the `return` keyword that aborts the execution of a function, immediately returning some value to the caller. In Lean, this is available in `do`-notation, and `return` halts the execution of a `do`-block, with `return`'s argument being the value returned from the monad. In other words, `List.find?` could have been written like this:

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => failure
  | x :: xs => do
    if p x then return x
    find? p xs
```

Early return in imperative languages is a bit like an exception that can only cause the current stack frame to be unwound. Both early return and exceptions terminate execution of a block of code, effectively replacing the surrounding code with the thrown value. Behind the scenes, early return in Lean is implemented using a version of `ExceptT`. Each `do`-block that uses early return is wrapped in an exception handler (in the sense of the function `tryCatch`). Early returns are translated to throwing the value as an exception, and the handlers catch the thrown value and return it immediately. In other words, the `do`-block's original return value type is also used as the exception type.

Making this more concrete, the helper function `runCatch` strips a layer of `ExceptT` from the top of a monad transformer stack when the exception type and return type are the same:

```lean
def runCatch [Monad m] (action : ExceptT α m α) : m α := do
  match ← action with
  | Except.ok x => pure x
  | Except.error x => pure x
```

The `do`-block in `List.find?` that uses early return is translated to a `do`-block that does not use early return by wrapping it in a use of `runCatch`, and replacing early returns with `throw`:

```lean
def List.find? (p : α → Bool) : List α → Option α
  | [] => failure
  | x :: xs =>
    runCatch do
      if p x then throw x else pure ()
      monadLift (find? p xs)
```

Another situation in which early return is useful is command-line applications that terminate early if the arguments or input are incorrect. Many programs begin with a section that validates arguments and inputs before proceeding to the main body of the program. The following version of [the greeting program `hello-name`](hello-world.md#running-a-program) checks that no command-line arguments were provided:

```lean
def main (argv : List String) : IO UInt32 := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
  let stderr ← IO.getStderr

  unless argv == [] do
    stderr.putStrLn s!"Expected no arguments, but got {argv.length}"
    return 1

  stdout.putStrLn "How would you like to be addressed?"
  stdout.flush

  let name := (← stdin.getLine).trimAscii
  if name.isEmpty then
    stderr.putStrLn s!"No name provided"
    return 1

  stdout.putStrLn s!"Hello, {name}!"

  return 0
```

Running it with no arguments and typing the name `David` yields the same result as the previous version:

Providing the name as a command-line argument instead of an answer causes an error:

And providing no name causes the other error:

The program that uses early return avoids needing to nest the control flow, as is done in this version that does not use early return:

```lean
def main (argv : List String) : IO UInt32 := do
  let stdin ← IO.getStdin
  let stdout ← IO.getStdout
  let stderr ← IO.getStderr

  if argv != [] then
    stderr.putStrLn s!"Expected no arguments, but got {argv.length}"
    pure 1
  else
    stdout.putStrLn "How would you like to be addressed?"
    stdout.flush

    let name := (← stdin.getLine).trimAscii
    if name.isEmpty then
      stderr.putStrLn s!"No name provided"
      pure 1
    else
      stdout.putStrLn s!"Hello, {name}!"
      pure 0
```

One important difference between early return in Lean and early return in imperative languages is that Lean's early return applies only to the current `do`-block. When the entire definition of a function is in the same `do` block, this difference doesn't matter. But if `do` occurs underneath some other structures, then the difference becomes apparent. For example, given the following definition of `greet`:

```lean
def greet (name : String) : String :=
  "Hello, " ++ Id.run do return name
```

the expression `greet "David"` evaluates to `"Hello, David"`, not just `"David"`.

### Loops {#loops}

Just as every program with mutable state can be rewritten to a program that passes the state as arguments, every loop can be rewritten as a recursive function. From one perspective, `List.find?` is most clear as a recursive function. After all, its definition mirrors the structure of the list: if the head passes the check, then it should be returned; otherwise look in the tail. When no more entries remain, the answer is `none`. From another perspective, `List.find?` is most clear as a loop. After all, the program consults the entries in order until a satisfactory one is found, at which point it terminates. If the loop terminates without having returned, the answer is `none`.

#### Looping with ForM {#looping-with-forM}

Lean includes a type class that describes looping over a container type. This class is called `ForM`:

```lean
class ForM (m : Type u → Type v) (γ : Type w₁)
    (α : outParam (Type w₂)) where
  forM (coll : γ) (f : α → m PUnit) : m PUnit
```

This class is quite general. The parameter `m` allows some desired effects and is typically a monad, `γ` is the collection to be looped over, and `α` is the type of elements from the collection. Usually, `m` is allowed to be any monad, but it is possible to have a data structure that e.g. only supports looping in `IO`. The method `forM` takes a collection and an action to be run for its effects on each element from the collection, and is then responsible for running the actions.

The instance for `List` allows `m` to be any monad, it sets `γ` to be `List α`, and sets the class's `α` to be the same `α` found in the list:

```lean
def List.forM [Monad m] : List α → (α → m PUnit) → m PUnit
  | [], _ => pure ()
  | x :: xs, action => do
    action x
    forM xs action

instance [Monad m] : ForM m (List α) α where
  forM := List.forM
```

The [function `doList` from `doug`](monad-transformers.md#reader-io-implementation) is `forM` for lists. `forM` can be used to make `countLetters` much shorter:

```lean
def countLetters (str : String) : StateT LetterCounts (Except Err) Unit :=
  forM str.toList fun c => do
    if c.isAlpha then
      if vowels.contains c then
        modify fun st => {st with vowels := st.vowels + 1}
      else if consonants.contains c then
        modify fun st => {st with consonants := st.consonants + 1}
    else throw (.notALetter c)
```

The instance for `Many` is very similar:

```lean
def Many.forM [Monad m] : Many α → (α → m PUnit) → m PUnit
  | Many.none, _ => pure ()
  | Many.more first rest, action => do
    action first
    forM (rest ()) action

instance [Monad m] : ForM m (Many α) α where
  forM := Many.forM
```

Because `γ` can be any type at all, `ForM` can support non-polymorphic collections. A very simple collection is one of the natural numbers less than some given number, in reverse order:

```lean
structure AllLessThan where
  num : Nat
```

Its `ForM` operator applies the provided action to each smaller `Nat`:

```lean
def AllLessThan.forM [Monad m]
    (coll : AllLessThan) (action : Nat → m Unit) :
    m Unit :=
  let rec countdown : Nat → m Unit
    | 0 => pure ()
    | n + 1 => do
      action n
      countdown n
  countdown coll.num

instance [Monad m] : ForM m AllLessThan Nat where
  forM := AllLessThan.forM
```

Running `IO.println` on each number less than five can be accomplished with `ForM`:

```lean
#eval forM { num := 5 : AllLessThan } IO.println
```

> **Output**
>
> ```text
> 4
> 3
> 2
> 1
> 0
> ```

An example `ForM` instance that works only in a particular monad is one that loops over the lines read from an IO stream, such as standard input:

```lean
structure LinesOf where
  stream : IO.FS.Stream

partial def LinesOf.forM
    (readFrom : LinesOf) (action : String → IO Unit) :
    IO Unit := do
  let line ← readFrom.stream.getLine
  if line == "" then return ()
  action line
  forM readFrom action

instance : ForM IO LinesOf String where
  forM := LinesOf.forM
```

The definition of `LinesOf.forM` is marked `partial` because there is no guarantee that the stream is finite. In this case, `IO.FS.Stream.getLine` works only in the `IO` monad, so no other monad can be used for looping.

This example program uses this looping construct to filter out lines that don't contain letters:

```lean
def main (argv : List String) : IO UInt32 := do
  if argv != [] then
    IO.eprintln "Unexpected arguments"
    return 1

  forM (LinesOf.mk (← IO.getStdin)) fun line => do
    if line.any (·.isAlpha) then
      IO.print line

  return 0
```

The file `test-data` contains:

```text
Hello!
!!!!!
12345
abc123

Ok

```

Invoking this program, which is stored in `ForMIO.lean`, yields the following output:

#### Stopping Iteration {#break}

Terminating a loop early is difficult to do with `ForM`. Writing a function that iterates over the `Nat`s in an `AllLessThan` only until `3` is reached requires a means of stopping the loop partway through. One way to achieve this is to use `ForM` with the `OptionT` monad transformer. The first step is to define `OptionT.exec`, which discards information about both the return value and whether or not the transformed computation succeeded:

```lean
def OptionT.exec [Applicative m] (action : OptionT m α) : m Unit :=
  action *> pure ()
```

Then, failure in the `OptionT` instance of `Alternative` can be used to terminate looping early:

```lean
def countToThree (n : Nat) : IO Unit :=
  let nums : AllLessThan := ⟨n⟩
  OptionT.exec (forM nums fun i => do
    if i < 3 then failure else IO.println i)
```

A quick test demonstrates that this solution works:

```lean
#eval countToThree 7
```

> **Output**
>
> ```text
> 6
> 5
> 4
> 3
> ```

However, this code is not so easy to read. Terminating a loop early is a common task, and Lean provides more syntactic sugar to make this easier. This same function can also be written as follows:

```lean
def countToThree (n : Nat) : IO Unit := do
  let nums : AllLessThan := ⟨n⟩
  for i in nums do
    if i < 3 then break
    IO.println i
```

Testing it reveals that it works just like the prior version:

```lean
#eval countToThree 7
```

> **Output**
>
> ```text
> 6
> 5
> 4
> 3
> ```

The `for`` ...``in`` ...``do`` ...` syntax desugars to the use of a type class called `ForIn`, which is a somewhat more complicated version of `ForM` that keeps track of state and early termination. The standard library provides an adapter that converts a `ForM` instance into a `ForIn` instance, called `ForM.forIn`. This adapter uses `StateT` and `ExceptT` internally, so it requires that the `ForM` instance can be used with monads built from monad transformers, rather than just one specific monad. To enable `for` loops based on a `ForM` instance, add something like the following, with appropriate replacements for `AllLessThan` and `Nat`:

```lean
instance [Monad m] : ForIn m AllLessThan Nat where
  forIn := ForM.forIn
```

Early return is supported in `for` loops. The translation of `do` blocks with early return into a use of an exception monad transformer applies equally well underneath `ForM` as the earlier use of `OptionT` to halt iteration does. This version of `List.find?` makes use of both:

```lean
def List.find? (p : α → Bool) (xs : List α) : Option α := do
  for x in xs do
    if p x then return x
  failure
```

In addition to `break`, `for` loops support `continue` to skip the rest of the loop body in an iteration. An alternative (but confusing) formulation of `List.find?` skips elements that don't satisfy the check:

```lean
def List.find? (p : α → Bool) (xs : List α) : Option α := do
  for x in xs do
    if not (p x) then continue
    return x
  failure
```

A **range** represents a series of consecutive elements of some type, from a lower bound to an upper bound. The bounds may be *open*, in which case the bound is not included in the range, or *closed*, in which case the bound is included in the range. Ranges may also be unbounded, continuing either infinitely or until they reach the least or greatest value in the type.

Ranges are represented by a collection of types with a naming convention that describes their bounds. Each type's name begins with `R`, and the next two letters determine the lower and upper bounds, respectively:

- `o` represents an open bound, where the bound value is not included.
- `c` represents a closed bound, where the bound value is included.
- `i` represents an infinite bound that does not restrict its range.

For example, the type `Std.Rco Nat` represents left-closed right-open sequences of `Nat`s that include their lower bound but omit their upper bound, and `Std.Roi Nat` represents infinite sequences of `Nat`s that begin just above their lower bound. Infinite bounds do not always result in infinite ranges; for example, even though a `Std.Rio Nat` has no lower bound, the sequence is finite because `Nat` itself has an inherent lower bound of `0`.

Lean has special syntax to construct ranges, in which each bound can be specified. A range is specified by placing three dots between its bounds, which may themselves be specified as either specific values or asterisks for unbounded ranges. For example, the range from `3` to `10` is written `3...10` and has type `Std.Rco Nat`. By default, ranges are left-closed right-open. This means that `3...10` includes `3` but does not include `10`. These defaults can be overridden: `<` can be used to specify an open upper or lower bound, and `=` can be used to specify a closed upper bound. `3<...=10` does not include `3`, but it does include `10`, while `3...=10` includes both and `3<...10` includes neither. `3<...=10` has type `Std.Roc Nat`, and `3<...10` has type `Std.Roo Nat`. The range `*...5` contains the numbers `0`, `1`, `2`, `3`, and `4`, while `3...*` contains all natural numbers that are greater than or equal to `3`.

Ranges are always in ascending order. If the lower bound of a range is greater than its upper bound, then it includes no values, rather than proceeding in reverse order. For example, `10...3` is empty.

Ranges can be used with `for` loops to draw values from the range when instances for the appropriate type classes exist. This program prints the even numbers from four to eight:

```lean
def fourToEight : IO Unit := do
  for i in 2...5 do
    IO.println (i * 2)
```

Running it yields:

> **Output**
>
> ```text
> 4
> 6
> 8
> ```

This displays the letters from `'l'` to `'p'`:

```lean
#eval do
  for letter in 'l'...='p' do
    IO.println letter
```

> **Output**
>
> ```text
> l
> m
> n
> o
> p
> ```

Finally, `for` loops support iterating over multiple collections in parallel, by separating the `in` clauses with commas. Looping halts when the first collection runs out of elements, so the declaration:

```lean
def parallelLoop := do
  for x in ["currant", "gooseberry", "rowan"], y in 'a'...'e' do
    IO.println (x, y)
```

produces three lines of output:

```lean
#eval parallelLoop
```

> **Output**
>
> ```text
> (currant, a)
> (gooseberry, b)
> (rowan, c)
> ```

Many data structures implement an enhanced version of the `ForIn` type class that adds evidence that the element was drawn from the collection to the loop body. These can be used by providing a name for the evidence prior to the name of the element. This function prints all the elements of an array together with their indices, and the compiler is able to determine that the array lookups are all safe due to the evidence `h`:

```lean
def printArray [ToString α] (xs : Array α) : IO Unit := do
  for h : i in 0...xs.size do
    IO.println s!"{i}:\t{xs[i]}"
```

In this example, `h` is evidence that `i ∈ 0...xs.size`, and the tactic that checks whether `xs[i]` is safe is able to transform this into evidence that `i < xs.size`.

### Mutable Variables {#let-mut}

In addition to early `return`, `else`-less `if`, and `for` loops, Lean supports local mutable variables within a `do` block. Behind the scenes, these mutable variables desugar to code that's equivalent to `StateT`, rather than being implemented by true mutable variables. Once again, functional programming is used to simulate imperative programming.

A local mutable variable is introduced with `let mut` instead of plain `let`. The definition `two`, which uses the identity monad `Id` to enable `do`-syntax without introducing any effects, counts to `2`:

```lean
def two : Nat := Id.run do
  let mut x := 0
  x := x + 1
  x := x + 1
  return x
```

This code is equivalent to a definition that uses `StateT` to add `1` twice:

```lean
def two : Nat :=
  let block : StateT Nat Id Nat := do
    modify (· + 1)
    modify (· + 1)
    return (← get)
  let (result, _finalState) := block 0
  result
```

Local mutable variables work well with all the other features of `do`-notation that provide convenient syntax for monad transformers. The definition `three` counts the number of entries in a three-entry list:

```lean
def three : Nat := Id.run do
  let mut x := 0
  for _ in [1, 2, 3] do
    x := x + 1
  return x
```

Similarly, `six` adds the entries in a list:

```lean
def six : Nat := Id.run do
  let mut x := 0
  for y in [1, 2, 3] do
    x := x + y
  return x
```

`List.count` counts the number of entries in a list that satisfy some check:

```lean
def List.count (p : α → Bool) (xs : List α) : Nat := Id.run do
  let mut found := 0
  for x in xs do
    if p x then found := found + 1
  return found
```

Local mutable variables can be more convenient to use and easier to read than an explicit local use of `StateT`. However, they don't have the full power of unrestricted mutable variables from imperative languages. In particular, they can only be modified in the `do`-block in which they are introduced. This means, for instance, that `for`-loops can't be replaced by otherwise-equivalent recursive helper functions. This version of `List.count`:

```lean
def List.count (p : α → Bool) (xs : List α) : Nat := Id.run do
  let mut found := 0
  let rec go : List α → Id Unit
    | [] => pure ()
    | y :: ys => do
      if p y then found := found + 1
      go ys
  return found
```

yields the following error on the attempted mutation of `found`:

> **Lean Error**
>
> ```text
> Variable `found` cannot be mutated. Only variables declared using `let mut` can be mutated.
>       If you did not intend to mutate but define `found`, consider using `let found` instead
> ```

This is because the recursive function is written in the identity monad, and only the monad of the `do`-block in which the variable is introduced is transformed with `StateT`.

### What counts as a `do` block? {#do-block-boundaries}

Many features of `do`-notation apply only to a single `do`-block. Early return terminates the current block, and mutable variables can only be mutated in the block that they are defined in. To use them effectively, it's important to know what counts as “the same block”.

Generally speaking, the indented block following the `do` keyword counts as a block, and the immediate sequence of statements underneath it are part of that block. Statements in independent blocks that are nonetheless contained in a block are not considered part of the block. However, the rules that govern what exactly counts as the same block are slightly subtle, so some examples are in order. The precise nature of the rules can be tested by setting up a program with a mutable variable and seeing where the mutation is allowed. This program has a mutation that is clearly in the same block as the mutable variable:

```lean
example : Id Unit := do
  let mut x := 0
  x := x + 1
```

When a mutation occurs in a `do`-block that is part of a `let`-statement that defines a name using `:=`, then it is not considered to be part of the block:

```lean
example : Id Unit := do
  let mut x := 0
  let other := do
    x := x + 1
  other
```

> **Lean Error**
>
> ```text
> Variable `x` cannot be mutated. Only variables declared using `let mut` can be mutated.
>       If you did not intend to mutate but define `x`, consider using `let x` instead
> ```

However, a `do`-block that occurs under a `let`-statement that defines a name using `←` is considered part of the surrounding block. The following program is accepted:

```lean
example : Id Unit := do
  let mut x := 0
  let other ← do
    x := x + 1
  pure other
```

Similarly, `do`-blocks that occur as arguments to functions are independent of their surrounding blocks. The following program is not accepted:

```lean
example : Id Unit := do
  let mut x := 0
  let addFour (y : Id Nat) := Id.run y + 4
  addFour do
    x := 5
```

> **Lean Error**
>
> ```text
> Variable `x` cannot be mutated. Only variables declared using `let mut` can be mutated.
>       If you did not intend to mutate but define `x`, consider using `let x` instead
> ```

If the `do` keyword is completely redundant, then it does not introduce a new block. This program is accepted, and is equivalent to the first one in this section:

```lean
example : Id Unit := do
  let mut x := 0
  do x := x + 1
```

The contents of branches under a `do` (such as those introduced by `match` or `if`) are considered to be part of the surrounding block, whether or not a redundant `do` is added. The following programs are all accepted:

```lean
example : Id Unit := do
  let mut x := 0
  if x > 2 then
    x := x + 1
```

```lean
example : Id Unit := do
  let mut x := 0
  if x > 2 then do
    x := x + 1
```

```lean
example : Id Unit := do
  let mut x := 0
  match true with
  | true => x := x + 1
  | false => x := 17
```

```lean
example : Id Unit := do
  let mut x := 0
  match true with
  | true => do
    x := x + 1
  | false => do
    x := 17
```

Similarly, the `do` that occurs as part of the `for` and `unless` syntax is just part of their syntax, and does not introduce a fresh `do`-block. These programs are also accepted:

```lean
example : Id Unit := do
  let mut x := 0
  for y in 1...5 do
   x := x + y
```

```lean
example : Id Unit := do
  let mut x := 0
  unless 1 < 5 do
    x := x + 1
```

### Imperative or Functional Programming? {#Functional-Programming-in-Lean--Monad-Transformers--More-do-Features--Imperative-or-Functional-Programming___}

The imperative features provided by Lean's `do`-notation allow many programs to very closely resemble their counterparts in languages like Rust, Java, or C#. This resemblance is very convenient when translating an imperative algorithm into Lean, and some tasks are just most naturally thought of imperatively. The introduction of monads and monad transformers enables imperative programs to be written in purely functional languages, and `do`-notation as a specialized syntax for monads (potentially locally transformed) allows functional programmers to have the best of both worlds: the strong reasoning principles afforded by immutability and a tight control over available effects through the type system are combined with syntax and libraries that allow programs that use effects to look familiar and be easy to read. Monads and monad transformers allow functional versus imperative programming to be a matter of perspective.

### Exercises {#monad-transformer-do-exercises}

- Rewrite `doug` to use `for` instead of the `doList` function.
- Are there other opportunities to use the features introduced in this section to improve the code? If so, use them!

## Additional Conveniences {#monad-transformer-conveniences}

### Pipe Operators {#pipe-operators}

Functions are normally written before their arguments. When reading a program from left to right, this promotes a view in which the function's *output* is paramount—the function has a goal to achieve (that is, a value to compute), and it receives arguments to support it in this process. But some programs are easier to understand in terms of an input that is successively refined to produce the output. For these situations, Lean provides a *pipeline* operator which is similar to the that provided by F#. Pipeline operators are useful in the same situations as Clojure's threading macros.

The pipeline `E₁ |> E₂` is short for `E₂ E₁`. For example, evaluating:

```lean
#eval some 5 |> toString
```

results in:

> **Output**
>
> ```text
> "(some 5)"
> ```

While this change of emphasis can make some programs more convenient to read, pipelines really come into their own when they contain many components.

With the definition:

```lean
def times3 (n : Nat) : Nat := n * 3
```

the following pipeline:

```lean
#eval 5 |> times3 |> toString |> ("It is " ++ ·)
```

yields:

> **Output**
>
> ```text
> "It is 15"
> ```

More generally, a series of pipelines `E₁ |> E₂ |> E₃ |> E₄` is short for nested function applications `E₄ (E₃ (E₂ E₁))`.

Pipelines may also be written in reverse. In this case, they do not place the subject of data transformation first; however, in cases where many nested parentheses pose a challenge for readers, they can clarify the steps of application. The prior example could be equivalently written as:

```lean
#eval ("It is " ++ ·) <| toString <| times3 <| 5
```

which is short for:

```lean
#eval ("It is " ++ ·) (toString (times3 5))
```

Lean's method dot notation that uses the name of the type before the dot to resolve the namespace of the operator after the dot serves a similar purpose to pipelines. Even without the pipeline operator, it is possible to write `[1, 2, 3].reverse` instead of `List.reverse [1, 2, 3]`. However, the pipeline operator is also useful for dotted functions when using many of them. `([1, 2, 3].reverse.drop 1).reverse` can also be written as `[1, 2, 3] |> List.reverse |> List.drop 1 |> List.reverse`. This version avoids having to parenthesize expressions simply because they accept arguments, and it recovers the convenience of a chain of method calls in languages like Kotlin or C#. However, it still requires the namespace to be provided by hand. As a final convenience, Lean provides the “pipeline dot” operator, which groups functions like the pipeline but uses the name of the type to resolve namespaces. With “pipeline dot”, the example can be rewritten to `[1, 2, 3] |>.reverse |>.drop 1 |>.reverse`.

### Infinite Loops {#infinite-loops}

Within a `do`-block, the `repeat` keyword introduces an infinite loop. For example, a program that spams the string `"Spam!"` can use it:

```lean
def spam : IO Unit := do
  repeat IO.println "Spam!"
```

A `repeat` loop supports `break` and `continue`, just like `for` loops.

The `dump` function from the [implementation of `feline`](hello-world.md#streams) uses a recursive function to run forever:

```lean
partial def dump (stream : IO.FS.Stream) : IO Unit := do
  let buf ← stream.read bufsize
  if buf.isEmpty then
    pure ()
  else
    let stdout ← IO.getStdout
    stdout.write buf
    dump stream
```

This function can be greatly shortened using `repeat`:

```lean
def dump (stream : IO.FS.Stream) : IO Unit := do
  let stdout ← IO.getStdout
  repeat do
    let buf ← stream.read bufsize
    if buf.isEmpty then break
    stdout.write buf
```

Neither `spam` nor `dump` need to be declared as `partial` because they are not themselves infinitely recursive. Instead, `repeat` makes use of a type whose `ForM` instance is `partial`. Partiality does not “infect” calling functions.

### While Loops {#while-loops}

When programming with local mutability, `while` loops can be a convenient alternative to `repeat` with an `if`-guarded `break`:

```lean
def dump (stream : IO.FS.Stream) : IO Unit := do
  let stdout ← IO.getStdout
  let mut buf ← stream.read bufsize
  while not buf.isEmpty do
    stdout.write buf
    buf ← stream.read bufsize
```

Behind the scenes, `while` is just a simpler notation for `repeat`.

## Summary {#monad-transformer-summary}

### Combining Monads {#Functional-Programming-in-Lean--Monad-Transformers--Summary--Combining-Monads}

When writing a monad from scratch, there are design patterns that tend to describe the ways that each effect is added to the monad. Reader effects are added by having the monad's type be a function from the reader's environment, state effects are added by including a function from the initial state to the value paired with the final state, failure or exceptions are added by including a sum type in the return type, and logging or other output is added by including a product type in the return type. Existing monads can be made part of the return type as well, allowing their effects to be included in the new monad.

These design patterns are made into a library of reusable software components by defining *monad transformers*, which add an effect to some base monad. Monad transformers take the simpler monad types as arguments, returning the enhanced monad types. At a minimum, a monad transformer should provide the following instances:

1. A `Monad` instance that assumes the inner type is already a monad
2. A `MonadLift` instance to translate an action from the inner monad to the transformed monad

Monad transformers may be implemented as polymorphic structures or inductive datatypes, but they are most often implemented as functions from the underlying monad type to the enhanced monad type.

### Type Classes for Effects {#Functional-Programming-in-Lean--Monad-Transformers--Summary--Type-Classes-for-Effects}

A common design pattern is to implement a particular effect by defining a monad that has the effect, a monad transformer that adds it to another monad, and a type class that provides a generic interface to the effect. This allows programs to be written that merely specify which effects they need, so the caller can provide any monad that has the right effects.

Sometimes, auxiliary type information (e.g. the state's type in a monad that provides state, or the exception's type in a monad that provides exceptions) is an output parameter, and sometimes it is not. The output parameter is most useful for simple programs that use each kind of effect only once, but it risks having the type checker commit to a the wrong type too early when multiple instances of the same effect are used in a given program. Thus, both versions are typically provided, with the ordinary-parameter version of the type class having a name that ends in `-Of`.

### Monad Transformers Don't Commute {#Functional-Programming-in-Lean--Monad-Transformers--Summary--Monad-Transformers-Don___t-Commute}

It is important to note that changing the order of transformers in a monad can change the meaning of programs that use the monad. For instance, re-ordering `StateT` and `ExceptT` can result either in programs that lose state modifications when exceptions are thrown or programs that keep changes. While most imperative languages provide only the latter, the increased flexibility provided by monad transformers demands thought and attention to choose the correct variety for the task at hand.

### `do`-Notation for Monad Transformers {#Functional-Programming-in-Lean--Monad-Transformers--Summary--do--Notation-for-Monad-Transformers}

Lean's `do`-blocks support early return, in which the block is terminated with some value, locally mutable variables, `for`-loops with `break` and `continue`, and single-branched `if`-statements. While this may seem to be introducing imperative features that would get in the way of using Lean to write proofs, it is in fact nothing more than a more convenient syntax for certain common uses of monad transformers. Behind the scenes, whatever monad the `do`-block is written in is transformed by appropriate uses of `ExceptT` and `StateT` to support these additional effects.
