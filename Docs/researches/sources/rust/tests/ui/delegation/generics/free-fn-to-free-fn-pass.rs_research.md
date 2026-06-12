# Research: sources/rust/tests/ui/delegation/generics/free-fn-to-free-fn-pass.rs

## Purpose
This run-pass test verifies generic free functions can be delegated to other free functions while preserving type and lifetime behavior.

## Important APIs/Data Structures
Module `to_reuse` defines `types<T, U>`, `late<'a, 'b>`, and `early<'a: 'a>`. Module-level `reuse` declarations expose them under the same names.

## Control Flow
`main()` calls the delegated functions and asserts tuple swapping, lifetime-independent addition, and explicit early-bound lifetime behavior.

## Dependencies
It uses `fn_delegation`, generic functions, late-bound lifetimes, and early-bound lifetimes.

## Integration Points
The test covers free-function delegation and generic argument ordering.

## Risks
Changing `early`'s lifetime bound could alter whether explicit lifetime arguments are accepted.

## Test/Build Signals
Expected signal is run-pass with assertions for `("str", 0)`, `3`, and `"hello world"`.
