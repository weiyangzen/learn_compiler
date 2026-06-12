# Research: sources/rust/tests/ui/parser/suggest-self-in-bare-function.rs

## Purpose
This parser test ensures the compiler does not suggest `self` for bare function parameters that omit a type. It covers free functions, inherent methods, and trait methods under edition 2018.

## Important APIs/Data Structures
The file defines `fn is_even(value)`, `struct S`, `impl S { fn is_even(value) }`, and `trait T { fn is_even(value) }`. The important malformed element is a function parameter named `value` without a type annotation.

## Control Flow
For each function-like item, the parser reads the parameter list and reaches `)` after `value`, where it expected `:`, `@`, or `|`. It emits the same parser error in all three contexts.

## Dependencies
The test uses only builtin syntax and the `//@ edition:2018` directive. It depends on function parameter parsing and diagnostic logic that avoids inappropriate `self` suggestions.

## Integration Points
The UI annotations check the parser error for free, impl, and trait functions. The comments also document expected absence of an RFC 1685 note.

## Risks
Diagnostics that special-case missing receiver syntax may accidentally trigger for any untyped first parameter. That would be misleading in bare functions and in methods where `value` is not intended as `self`.

## Test/Build Signals
The expected build fails with three `expected one of ':', '@', or '|', found ')'` errors and no suggestion to add `self`. Stability of omitted notes is part of the diagnostic contract.
