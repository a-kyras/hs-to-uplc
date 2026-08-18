# Introduction

This document is a write-up of practical research into how Plinth (PlutusTx) compiles Haskell source down to on-chain
executable code, how that code is evaluated by the CEK machine, and how execution cost is calculated.

**Disclaimer:** this document was produced through an interactive research session combining human direction and AI
assistance (Claude). Explanations, code dumps, and structural decisions were iteratively verified against compiler
output and official documentation rather than taken from AI output at face value. Treat claims here as a working
understanding built through experimentation, not as an authoritative specification.

## Pipeline Overview

Smart contract logic written in Haskell goes through several distinct intermediate representations before it becomes something a Cardano node can execute:

1. **Haskell source.** Ordinary Haskell
2. **GHC Core (System FC).** GHC's own internal representation, produced by its standard desugaring and simplification passes.
3. **PIR (Plutus Intermediate Representation).** The Plinth plugin's own intermediate language,
   translated from Core. Still typed, and still has named algebraic datatypes (e.g. `Maybe`, `Unit`) and functions
4. **UPLC (Untyped Plutus Core).** The final, fully-erased lambda calculus form

## Setup
All experimentation was done on internal [plinth-setup](https://github.com/vacuumlabs/plinth-setup) repository. This
text will only describe steps how to make changes to it, to see live changes and enable experimentation.

# Haskell -> GHC Core
There isn't anything noteworthy in context of Plinth/UPLC. It is possible to see GHC core that is fed to the Plinth
GHC Plugin, that generates PIR:

Update `library always-true-validator` stanza in `always-true.cabal`:
```cabal
library always-true-validator
  import:          plinth-options, plutus-deps
  hs-source-dirs:  src
  build-depends:   base
  exposed-modules: AlwaysTrue
  ghc-options:     -ddump-simpl -ddump-to-file -fforce-recomp
```
Change is to add the new `ghc-options` line. It should be possible, to just call the ghc build with these options, but
at least on my machine, they were ignored and this solution has been needed.

Run
```shell
$ cabal build lib:always-true-validator
```
In the `dist-newstyle` folder, the dump file's exact path depends on your platform/GHC version triple (e.g.
`dist-newstyle/build/.../always-true-validator/src/AlwaysTrue.dump-simpl`).


## GHC Core
Generated file contains two main blocks:

```
==================== Simplified expression ====================
PlutusTx.TH.compile
  @(PlutusTx.Builtins.Internal.BuiltinData
    -> PlutusTx.Builtins.Internal.BuiltinUnit)
  (Language.Haskell.TH.Syntax.unsafeCodeCoerce
     @GHC.Types.LiftedRep
     @(PlutusTx.Builtins.Internal.BuiltinData
       -> PlutusTx.Builtins.Internal.BuiltinUnit)
     @Language.Haskell.TH.Syntax.Q
     Language.Haskell.TH.Syntax.$fQuoteQ
     (Language.Haskell.TH.Lib.Internal.varE
        @Language.Haskell.TH.Syntax.Q
        Language.Haskell.TH.Syntax.$fQuoteQ
        (Language.Haskell.TH.Syntax.mkNameG_v
           (GHC.CString.unpackCString#
              "always-true-0.1.0.0-inplace-always-true-validator"#)
           (GHC.CString.unpackCString# "AlwaysTrue"#)
           (GHC.CString.unpackCString# "alwaysTrueValidator"#))))
```
This is just expanded template Haskell expression `$$(PlutusTx.compile [||alwaysTrueValidator||])`. Where instead of actual validator body, it is looking for alwaysTrueValidator function in global scope.
Nothing interesting here.

```
==================== Tidy Core ====================
...

-- RHS size: {terms: 5, types: 3, coercions: 0, joins: 0/0}
alwaysTrueValidator [InlPrag=INLINABLE]
  :: BuiltinData -> PlutusTx.BuiltinUnit
[GblId,
 Arity=1,
 Unf=Unf{Src=StableUser, TopLvl=True,
         Value=True, ConLike=True, WorkFree=True, Expandable=True,
         Guidance=ALWAYS_IF(arity=1,unsat_ok=True,boring_ok=True)
         Tmpl= \ (ds_d61C [Occ=Once1!] :: BuiltinData) ->
                 case ds_d61C of
                 { PlutusTx.Builtins.Internal.BuiltinData _ [Occ=Dead] ->
                 PlutusTx.Builtins.Internal.unitval
                 }}]
alwaysTrueValidator
  = \ (ds_d61C :: BuiltinData) ->
      case ds_d61C of
      { PlutusTx.Builtins.Internal.BuiltinData ipv_s6ay ->
      PlutusTx.Builtins.Internal.unitval
      }

...
```

In the second block, the interesting part is expanded alwaysTrueValidator definition, that is looked up in the first `Simplified Expression` block.

## Tidy Core explanation
```
alwaysTrueValidator [InlPrag=INLINABLE]
  :: BuiltinData -> PlutusTx.BuiltinUnit
```
Top level binding named `alwaysTrueValidator`, taking single argument of type BuiltinData and returning BuiltinUnit.

```
[GblId,
 Arity=1,
 Unf=Unf{Src=StableUser, TopLvl=True,
         Value=True, ConLike=True, WorkFree=True, Expandable=True,
         Guidance=ALWAYS_IF(arity=1,unsat_ok=True,boring_ok=True)
         Tmpl= \ (ds_d61C [Occ=Once1!] :: BuiltinData) ->
                 case ds_d61C of
                 { PlutusTx.Builtins.Internal.BuiltinData _ [Occ=Dead] ->
                 PlutusTx.Builtins.Internal.unitval
                 }}]
```
- `GblId` - Global Identifier
- `Arity=1` - Takes 1 argument
- `Unf={...}` - Body unfolding - What the body of the function actually is.
  - `Src=StableUser` - Unfolding came from `INLINABLE`, not from GHC guessing how to inline this (driven by InlPrag in top level binding). Stable here also guarantees that the later optimization passes won't discard this.
  - `TopLvl=True` - Is top level binding
  - `Value=True` - Fully formed value (in this case a lambda function), that does not require further evaluation
  - `ConLike=True`, `WorkFree=True`, `Expandable=True` - GHC heuristics used by the inliner to judge how cheap this term is to duplicate - not relevant here.
  - `Guidance=ALWAYS_IF(...)` - Rule GHC's own inliner uses to decide when to inline this binding - governs GHC's optimizer, not the Plinth compilation - not relevant here.
  - `Tmpl= ...` - Template, i.e. the actual body stored.

```
\ (ds_d61C [Occ=Once1!] :: BuiltinData) ->
  case ds_d61C of
  { PlutusTx.Builtins.Internal.BuiltinData _ [Occ=Dead] ->
  PlutusTx.Builtins.Internal.unitval
  }
```

- `\ (ds_d61C [Occ=Once1!] :: BuiltinData) -> ...` - Lambda taking single argument of type `BuiltinData`, with occurrence info (`Occ=Once1!`) saying that the argument is used exactly once - GHC optimization, not relevant.
- `case ds_d61C of { BuiltinData _ [Occ=Dead] -> ... }` - This just unwraps the BuiltinData (which is a newtype wrapper around underlying data) and ignores the content (that's why the occurrence info says this is dead code).
- `-> unitval` - Ignore incoming data, return `unitval`, in context of a validator - always accept.

IMO the most interesting part is the returned value from the `case`-match, which directly returns `PlutusTx.Builtins.Internal.unitval`. As a reminder, the Haskell validator looks like this:
```haskell
alwaysTrueValidator _ = PlutusTx.check PlutusTx.True

-- Copy-paste of source code of `PlutusTx.check`
import PlutusTx.Builtins.Internal qualified as BI

check :: Bool -> BI.BuiltinUnit
check b = if b then BI.unitval else traceError checkHasFailedError
```
As this shows, a constant-folding optimization happened during generation of the GHC Core: since `check` is a pure
function - for the same input it always produces the same output - and `alwaysTrueValidator` passes it a compile-time
constant (`True`), GHC can evaluate the whole call at compile time and inline the resulting constant value.

# Plutus Intermediate Representation (PIR)
 
It can be generated using Plutus-provided utilities. The examples below were generated with the following changes to the plinth-setup repo:
 
1. Updated `always-true.cabal` to contain a new executable stanza:
```cabal
executable inspect
  import: plinth-options, plutus-deps
  hs-source-dirs: app
  main-is: Inspect.hs
  build-depends: base, always-true-validator, plutus-tx, plutus-core
```
 
2. Created an inspection executable program in the `app` folder named `Inspect.hs`, with the following content:
```haskell
import PlutusTx.Code ( getPirNoAnn )
import PlutusCore.Pretty ( prettyReadableSimple )
import AlwaysTrue ( alwaysTrueScript )
 
main :: IO ()
main = do
    print (prettyReadableSimple (getPirNoAnn alwaysTrueScript))
```
 
Running `cabal run inspect` produces readable PIR:
```PIR
program 1.1.0 (\(ds : data) -> ())
```
There isn't much to say about this: the validator is a lambda that returns a unit value for any input, which is the same as saying it validates for any input (this is the default validator in this repo). To have something more interesting, I changed `alwaysTrueValidator` to, in fact, not always be true:
```haskell
{-# LANGUAGE NoImplicitPrelude #-}
module AlwaysTrue where
 
import PlutusTx
import PlutusTx.Prelude
import PlutusTx.Builtins
 
-- | Validates only if provided datums contains even integer.
{-# INLINEABLE alwaysTrueValidator #-}
alwaysTrueValidator :: BuiltinData -> BuiltinUnit
alwaysTrueValidator ctx = maybe 
    (error ())
    (\value -> check (value `modInteger` 2 == 0))
    (fromBuiltinData ctx)
 
-- | Hand the above to the plugin. This splice is the actual test of the setup.
alwaysTrueScript :: CompiledCode (BuiltinData -> BuiltinUnit)
alwaysTrueScript = $$(compile [||alwaysTrueValidator||])
```
This validator produces more interesting PIR:
```
let
  data (Maybe :: * -> *) a | Maybe_match where
    Just : a -> Maybe a
    Nothing : Maybe a
  data Unit | Unit_match where
    Unit : Unit
in
\(ctx : data) ->
  let
    !b : unit = error {unit}
  in
  Maybe_match
    {integer}
    (chooseData
        {Unit -> Maybe integer}
        ctx
        (\(ds : Unit) ->
          (let
              b = list data
            in
            /\r ->
              \(p : pair integer b) (f : integer -> b -> r) ->
                f (fstPair {integer} {b} p) (sndPair {integer} {b} p))
            {Maybe integer}
            (unConstrData ctx)
            (\(l : integer) (r : list data) -> Nothing {integer}))
        (\(ds : Unit) ->
          let
            !ds : list (pair data data) = unMapData ctx
          in
          Nothing {integer})
        (\(ds : Unit) ->
          let
            !ds : list data = unListData ctx
          in
          Nothing {integer})
        (\(ds : Unit) -> Just {integer} (unIData ctx))
        (\(ds : Unit) ->
          let
            !ds : bytestring = unBData ctx
          in
          Nothing {integer})
        Unit)
    {all dead. unit}
    (\(a : integer) ->
        /\dead ->
          ifThenElse
            {all dead. unit}
            (equalsInteger 0 (modInteger a 2))
            (/\dead -> ())
            (/\dead -> let !x : Unit = trace {Unit} "PT5" Unit in error {unit})
            {all dead. dead})
    (/\dead -> b)
    {all dead. dead}
```
 
It is still lambda calculus, but in comparison to GHC Core and UPLC, there is prominent and explicit typing. But in comparison to GHC Core, this representation is no longer lazy by default. In addition, there are specific ways of passing arguments to functions:
 
1. Passing values to functions: `\(ctx : data) -> ...`. These work similarly to how they do in Haskell, so something like `f v1 v2` is calling a function with two arguments `v1` and `v2`. Example in code, which runs the parity check (`==` is desugared in GHC Core, not PIR):
```
(equalsInteger 0 (modInteger a 2))
```
 
2. Passing types to functions: `/\dead -> ...`. Called by supplying a type in curly braces: `f {unit}`. This exists to support polymorphic methods and types like `Maybe`. This is prominently (ab)used in PIR to enforce lazy evaluation by wrapping branches in such a function - (those `/\dead -> ...` branches everywhere). Example in the code:
```
error {unit}
```
 
3. Passing both types and values - this is just a consequence of the previous point. If a polymorphic function takes both kinds of arguments, there needs to be a lambda accepting both types and values. Example from code: `fstPair` returns the first value from any pair. Because a pair is a tuple of two types, `fstPair` is polymorphic over the two types in the tuple, so it needs to accept two type arguments and the pair itself as a third argument:
```
fstPair {integer} {b} p
```
## Dissecting PIR
 
```
let
  data (Maybe :: * -> *) a | Maybe_match where
    Just : a -> Maybe a
    Nothing : Maybe a
  data Unit | Unit_match where
    Unit : Unit
in
...
```
Top-level declaration of the datatypes used in the actual body of the function.
 
- `data (Maybe :: ...) a | ...` - declares the `Maybe` type, parametrized over `a`
- `Just : a -> Maybe a` and `Nothing : Maybe a` - the two constructors defined for the datatype `Maybe`
- `Maybe_match` - compiler-generated eliminator function for the `Maybe` type.
- `data Unit ...` - same as `Maybe`, but for the `Unit` type, which has a single constructor.
For every declared datatype T, PIR generates a matching function (`T_match`), whose job is, for a
given value of type T and one branch per defined constructor, to run whichever branch corresponds to the
constructor the value actually has. The `Maybe_match` declaration looks something like:
```
Maybe_match : all a. Maybe a -> all r. (a -> r) -> r -> r
```
If we need to convert `Maybe` to some common result `r`, we need to pass:
1. `Maybe` as the first value argument
2. a handler function converting `a` into `r`, used if the provided `Maybe` value corresponds to the `Just a` constructor
3. a value of `r`, used if the `Maybe` value is `Nothing`
---
 
```
\(ctx : data) ->
  let
    ...
  in
  Maybe_match
    {integer}
    (chooseData ...)
    {all dead. unit}
    (\(a : integer) -> /\dead -> ...)
    (/\dead -> ...)
    {all dead. dead}
```
The body of the validator, which is a lambda taking a value of type `data` as its only argument.
The body of the function contains an invocation of the `Maybe_match` eliminator with arguments:
 
1. `{integer}` - instantiates `a` to `integer`. This corresponds to the `all a.` part of `Maybe_match`.
2. `(chooseData ...)` - the function that converts `ctx : data` to `Maybe integer`, corresponding to the `Maybe a ->` part of `Maybe_match`.
3. `{all dead. unit}` - instantiates the result type of the function. This type is a function that returns a unit value for any provided type. This corresponds to `all r.`.
4. `\(a : integer) -> /\dead -> ...` - the handler for the `Just a` constructor. Here `a` is `integer`, and the output is a function taking a type and producing a value of that instantiated result type. Corresponds to `(a -> r) ->` in the declaration.
5. `(/\dead -> ...)` - the handler for `Nothing`. Corresponds to `r ->`.
There is still the final `{all dead. dead}` at the end. This forces open and evaluates whichever branch `Maybe_match` selected. The common type `r` returned by both handlers is `all dead. unit` - a function that, given any type, produces `unit`, without ever actually using that type internally. Because the type argument is never used, any type would work equally well here (`{integer}`, `{unit}`, etc.) - `{all dead. dead}` is simply the compiler's conventional choice of throwaway type, reused as its default filler wherever one is needed, not a value with any special significance of its own.
 
```
(chooseData
  {Unit -> Maybe integer}
  ctx
  (\(ds : Unit) ->
    (let
        b = list data
      in
      /\r ->
        \(p : pair integer b) (f : integer -> b -> r) ->
          f (fstPair {integer} {b} p) (sndPair {integer} {b} p))
      {Maybe integer}
      (unConstrData ctx)
      (\(l : integer) (r : list data) -> Nothing {integer}))
  (\(ds : Unit) ->
    let
      !ds : list (pair data data) = unMapData ctx
    in
    Nothing {integer})
  (\(ds : Unit) ->
    let
      !ds : list data = unListData ctx
    in
    Nothing {integer})
  (\(ds : Unit) -> Just {integer} (unIData ctx))
  (\(ds : Unit) ->
    let
      !ds : bytestring = unBData ctx
    in
    Nothing {integer})
  Unit)
```
This is a `builtin` call that behaves similarly to the `T_match` eliminators above. `data` is an opaque datatype that can hold one of 5 different shapes (`Constr`uctor tag, `Map`, `List`, `I`nteger, `B`ytestring).
Since we only care about `I`ntegers, the fourth handler (second to last) is the only one that actually returns the `Just` constructor. All other handlers just return `Nothing {integer}`. The noise in the other branches comes from unwrapping the `data` value into its respective shape (`unMapData`, `unListData`, `unBData`) before discarding the result - note the `!` on each binding, which forces that unwrapping to happen immediately rather than lazily. This means a malformed data value can still cause a failure here even though the unwrapped result itself is never used.
 
```
(\(a : integer) ->
  /\dead ->
    ifThenElse
      {all dead. unit}
      (equalsInteger 0 (modInteger a 2))
      (/\dead -> ())
      (/\dead -> let !x : Unit = trace {Unit} "PT5" Unit in error {unit})
      {all dead. dead})
```
The handler for the `Just {integer} a` variant. The common `r` from the `Maybe_match` call was `{all dead. unit}` - a function returning `unit` for any provided type. The body calls the polymorphic `ifThenElse` builtin, which works similarly to an eliminator over a boolean:
`ifThenElse : all a. Bool -> a -> a -> a`
 
The first type argument again fixes the common return type of this call to the lazily-evaluated branch function that returns `unit` for any provided type. Then the condition to check is provided. If the condition is `True`, the branch that returns the unit value is selected.
 
The `False` branch is a bit more interesting, as it shows how error tracing is done through a `let .. in` construct: `trace` logs the message `"PT5"` before the final `error {unit}` runs. The `error {unit}` is what actually halts the validator and rejects the transaction.
 
Again, the final `{all dead. dead}` here is the type passed to force open and run the branch `ifThenElse` selected.
 
IMO, readers should be able to deduce the rest of the generated PIR from these descriptions.

# Untyped Plutus Core (UPLC)`
Can be generated similarly to the PIR. By replacing the `Inspect.hs` with:
```haskell
import PlutusTx.Code ( getPirNoAnn, getPlcNoAnn )
import PlutusCore.Pretty ( prettyReadableSimple, prettyReadable )
import AlwaysTrue ( alwaysTrueScript )

main :: IO ()
main = do
    -- print (prettyReadableSimple (getPirNoAnn alwaysTrueScript))
    print (prettyClassic (getPlcNoAnn alwaysTrueScript))
```

The output is more brainfuck-y:

```
(case
  (constr
    0
    (force (force (builtin fstPair)))
    (force (builtin chooseData))
    (force (builtin ifThenElse))
    (force (force (builtin sndPair)))
    (force (builtin trace))
  )
  (lam
    forced!0
    (lam
      forced!0
      (lam
        forced!0
        (lam
          forced!0
          (lam
            forced!0
            (lam
              ctx!0
              [
                (lam
                  cse!0
                  (case
                    (case
                      (constr
                        0
                        ctx!2
                        (lam
                          ds!0
                          [
                            (lam
                              p!0
                              [
                                (lam
                                  l!0
                                  [ (lam r!0 (constr 1)) [ forced!7 p!2 ] ]
                                )
                                [ forced!9 p!1 ]
                              ]
                            )
                            [ (builtin unConstrData) ctx!3 ]
                          ]
                        )
                        (lam
                          ds!0
                          [
                            (lam ds!0 (constr 1))
                            [ (builtin unMapData) ctx!3 ]
                          ]
                        )
                        (lam
                          ds!0
                          [
                            (lam ds!0 (constr 1))
                            [ (builtin unListData) ctx!3 ]
                          ]
                        )
                        (lam ds!0 (constr 0 [ (builtin unIData) ctx!3 ]))
                        (lam
                          ds!0
                          [
                            (lam ds!0 (constr 1)) [ (builtin unBData) ctx!3 ]
                          ]
                        )
                        (constr 0)
                      )
                      forced!6
                    )
                    (lam
                      a!0
                      (force
                        (case
                          (constr
                            0
                            [
                              [ (builtin equalsInteger) (con integer 0) ]
                              [ [ (builtin modInteger) a!1 ] (con integer 2) ]
                            ]
                            (delay (con unit ()))
                            (delay
                              [
                                (lam x!0 cse!3)
                                [ [ forced!4 (con string "PT5") ] (constr 0) ]
                              ]
                            )
                          )
                          forced!6
                        )
                      )
                    )
                    cse!1
                  )
                )
                (error)
              ]
            )
          )
        )
      )
    )
  )
)
```

The problems with reading this:
There are no types and variables can be define only as arguments of lambdas + there is only 10 terms supported by the language:
1. `lam` - lambda function taking one value argument
2. `con` - constant value
3. `var` - reference to variable bound by enclosing lambda
4. Function application (`[f a]`) - call to a function
5. `builtin` - reference to one of the fixed primitive operations (e.g.: `modInteger`)
6. `delay` - package terms, without evaluating them
7. `force` - unpack single layer of `delay` and evaluate it (+ it is used to satisfy the type arguments slots needed by polymorphic builtins)
8. `error` - immediatelly halts evaluation as failure (not a lambda, does not take arguments).
9. `constr` - constructor for tagged union
10. `case` - branch on tagged union

In addition the variables are not actually named as in normal languages, but rather denoted with DeBruijn indices:
```
(lam
  forced!0
  (lam
    forced!0
  ...
  )
)
```
These two `forced!0` variables are different variables, but in the output, they reads as same variable.

## Reading DeBruijn indices
Because all lambdas take exactly one argument, instead of using the variable names, one counts how many lambda boundaries needs to be crossed to get to the correct refering variable. For example:
```
\x -> \y -> x
```
To get to the `x` it needs to cross one boundary (`(\x -> (\y -> x))`) so it would write in DeBruijn as:
```
\_ -> \_ -> 1
 +----------+
```

In comparison:
```
\x -> \y -> y
```
The final `y` is from nearest binder, and in the DeBruijn notation:
```
\_ -> \_ -> 0
       +----+
```

The generated UPLC is using "named DeBruijn" indices (e.g.: `force!0`) -> The name is either name from previous compilation step, or some name assigned by compiler (=> It is required, but does not help anything). The value after exclamation mark is the DeBruijn index. 

Same case for why the argument is named in `lam`bda definition, it is left behind by compiler in this representation and is not present in final compiled unnamed DeBrujn format.

For easier explanation, here is same UPLC converted from named DeBruijn to named variables:
```
(case
  (constr
    0
    (force (force (builtin fstPair)))
    (force (builtin chooseData))
    (force (builtin ifThenElse))
    (force (force (builtin sndPair)))
    (force (builtin trace))
  )
  (lam fstPair
    (lam chooseData
      (lam ifThenElse
        (lam sndPair
          (lam trace
            (lam ctx
              [
                (lam decodeFailure
                  (case
                    (case
                      (constr
                        0
                        ctx
                        (lam _
                          [
                            (lam pair
                              [
                                (lam tag
                                  [ (lam fields (constr 1)) [ sndPair pair ] ]
                                )
                                [ fstPair pair ]
                              ]
                            )
                            [ (builtin unConstrData) ctx ]
                          ]
                        )
                        (lam _
                          [ (lam _ (constr 1)) [ (builtin unMapData) ctx ] ]
                        )
                        (lam _
                          [ (lam _ (constr 1)) [ (builtin unListData) ctx ] ]
                        )
                        (lam _ (constr 0 [ (builtin unIData) ctx ]))
                        (lam _
                          [ (lam _ (constr 1)) [ (builtin unBData) ctx ] ]
                        )
                        (constr 0)
                      )
                      chooseData
                    )
                    (lam n
                      (force
                        (case
                          (constr
                            0
                            [
                              [ (builtin equalsInteger) (con integer 0) ]
                              [ [ (builtin modInteger) n ] (con integer 2) ]
                            ]
                            (delay (con unit ()))
                            (delay
                              [
                                (lam _ decodeFailure)
                                [ [ trace (con string "PT5") ] (constr 0) ]
                              ]
                            )
                          )
                          ifThenElse
                        )
                      )
                    )
                    decodeFailure
                  )
                )
                (error)
              ]
            )
          )
        )
      )
    )
  )
)
```

Understandably, readability did not really improved with this change, but helps with showing whats going on, and how things works.

## Dissecting UPLC
Starting from top:
```
(case
  (constr
    0
    (force (force (builtin fstPair)))
    (force (builtin chooseData))
    (force (builtin ifThenElse))
    (force (force (builtin sndPair)))
    (force (builtin trace))
  )
  (lam ...)
)
```

`case` works like `ifThenElse`, but instead of two possible values (True/False) it works on tagged unions, where tag discriminant corresponds to the branch that is chosen. Union also contains list of arguments, and **all** of them are applied on the chosen branch.

`constr` constructs tagged union: First argument is the discriminant and after that is list of arguments.

The last argument (strudel of `(lam _ (lam _ (...)))`) is the only possible branch that can be chosen.

Why using `case` on single option tho? To simplify the argument application (and thus reduce size of the final code), as `case` applies all arguments at once. Other option is the expand strudel with function applications: 
```
[(lam fstPair 
  [lam chooseData 
    (...) 
    (force (builtin chooseData))]) 
  (force (force (builtin fstPair)))
]
```

Another thing to explain here is the `force`s scattered throughout. As mentioned before, `force` is used to trigger evaluation of `delay`-ed terms. But here it's applied to a `builtin`, and that's because `force` is also used to satisfy the type arguments of polymorphic functions (a.k.a. builtins). From the PIR, the `fstPair` call included passing two types and a pair value: `(fstPair {integer} {b} p)`.

As UPLC is untyped, these polymorphic type slots need to be "peeled off" with `force` (as many times as needed, until all polymorphic type slots are gone): `(force (force (builtin fstPair)))`.

---
```
(lam fstPair
  (lam chooseData
    (lam ifThenElse
      (lam sndPair
        (lam trace
          (lam ctx
            [...]
          )
        )
      )
    )
  )
)
```

`lam`bdas always take a single argument, so to build a function that has all the required builtins in scope and also accepts the `ctx : data`, it is built as a chain of such single-argument lambdas. The first five layers bind the peeled (pre-forced) builtins, for reuse and to reduce code size; the sixth and last binds the on-chain datum, provided during script execution.

---

```
[
  (lam decodeFailure
    (case
      (case
        (constr
          0
          ctx
          (lam _
            [
              (lam pair
                [
                  (lam tag
                    [ (lam fields (constr 1)) [ sndPair pair ] ]
                  )
                  [ fstPair pair ]
                ]
              )
              [ (builtin unConstrData) ctx ]
            ]
          )
          (lam _
            [ (lam _ (constr 1)) [ (builtin unMapData) ctx ] ]
          )
          (lam _
            [ (lam _ (constr 1)) [ (builtin unListData) ctx ] ]
          )
          (lam _ (constr 0 [ (builtin unIData) ctx ]))
          (lam _
            [ (lam _ (constr 1)) [ (builtin unBData) ctx ] ]
          )
          (constr 0)
        )
        chooseData
      )
      (...)
      decodeFailure
    )
  )
  (error)
]
```
This is the body of the actual validator. It consists of applying a specific `lam`bda - whose parameter, `decodeFailure`, stands for the failure path - to the term `(error)`.

Inside, there is again a `case` on a `constr 0`, used to apply several arguments to a function at once. In this case, the arguments are the five handlers for the `data` constructor shapes, applied to the `chooseData` builtin.

Here is the untyped part of the UPLC. While PIR had a named datatype for `Maybe`, UPLC constructs an untyped tagged union instead.
`(constr 1)` is the representation of `Nothing`, and `(constr 0 [ (builtin unIData) ctx ])` does the same job as `Just (unIData ctx)` did in PIR.

Same as in PIR, the fourth `lam`bda handler is for the `I`nteger variant of `ctx`, and is the only one returning `constr 0 [...]` (i.e. `Just`). All four other handlers return `constr 1` (i.e. `Nothing`).

---
The final part is the handler for when an integer has been extracted from `ctx`, which was left out of the previous example:
```
(lam n
  (force
    (case
      (constr
        0
        [
          [ (builtin equalsInteger) (con integer 0) ]
          [ [ (builtin modInteger) n ] (con integer 2) ]
        ]
        (delay (con unit ()))
        (delay
          [
            (lam _ decodeFailure)
            [ [ trace (con string "PT5") ] (constr 0) ]
          ]
        )
      )
      ifThenElse
    )
  )
)
```

This handler (bound to `n`, the decoded integer) is the one `chooseData` invokes with the `Just`-carried field as its sole argument. It then applies the `(case (constr 0 ...))` trick again, this time to call `ifThenElse`.

The first argument builds the condition through a chain of four function applications:
```
[
  [ (builtin equalsInteger) (con integer 0) ]
  [ [ (builtin modInteger) n ] (con integer 2) ]
]
```
Because lambdas only take a single argument, this happens through partial application:

1. First, `equalsInteger` is partially applied to the constant `0`, building "`isEqualToZero`" - a new function that takes one argument and returns true if that argument is `0`:
```
[ (builtin equalsInteger) (con integer 0) ]
```

2. Second, a partial application creates "`nModuloX`" - a new function that takes an integer `x` and returns `n modulo x`:
```
[ (builtin modInteger) n ]
```

3. Then `n mod x` is evaluated by applying the constant `2` to the function from the previous step. This evaluates to an integer:
```
[ "nModuloX" (con integer 2) ]
```

4. Applying the integer from the previous step to the "`isEqualToZero`" function from step 1 produces the final boolean value (or its UPLC equivalent):
```
[ "isEqualToZero" "nModulo2" ]
```

The two remaining arguments to the `case`, evaluated after the condition, are the two handlers for the True/False branches (in their UPLC representation):
```
(delay (con unit ()))
(delay
  [
    (lam _ decodeFailure)
    [ [ trace (con string "PT5") ] (constr 0) ]
  ]
)
```
The first returns the constant unit value. The second evaluates the `decodeFailure` bound variable (i.e. the `error` term), in addition to logging a trace message.