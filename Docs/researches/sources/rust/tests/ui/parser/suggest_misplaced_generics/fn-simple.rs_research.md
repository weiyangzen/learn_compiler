# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/fn-simple.rs

## Purpose
This rustfix UI test verifies the simplest misplaced generic parameter suggestion for functions. It covers `fn<T> id` and expects guidance to write `fn id<T>`.

## Important APIs/Data Structures
The file contains invalid generic identity function `fn<T> id(x: T) -> T { x }`. The important syntax is a single type parameter before the function name.

## Control Flow
The parser sees `fn`, then `<` where the function identifier should be. It reports `expected identifier, found '<'`, recovers the misplaced generic list, and suggests placing it after `id`.

## Dependencies
The file is self-contained and uses only generic function syntax. It depends on function item parser diagnostics and rustfix suggestion generation.

## Integration Points
The `//@ run-rustfix` directive validates that the help can be applied mechanically. This is the baseline case for the larger misplaced-generics test set.

## Risks
If the parser starts accepting keyword-preceded generics, it could mask this syntax error. If recovery misses the name span, the fix may not know where to reinsert `<T>`.

## Test/Build Signals
The expected signal is a parser error at `<` and help saying to place the generic parameter name after the fn name. Rustfix should yield a normal `fn id<T>(...)` signature.
