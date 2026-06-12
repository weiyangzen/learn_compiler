# Research: sources/rust/tests/ui/delegation/auxiliary/recursive-delegation-aux.rs

## Purpose
This auxiliary crate covers recursive or chained function delegation through `reuse` aliases.

## Important APIs/Data Structures
It defines private `foo()`, delegates it as `bar`, then publicly delegates `bar` as `goo`.

## Control Flow
The generated `bar` and `goo` wrappers ultimately call the empty `foo()` function.

## Dependencies
It uses the unstable `fn_delegation` feature.

## Integration Points
Downstream tests can import `goo` to verify that delegated functions can themselves be delegated.

## Risks
Making `foo` public or removing the intermediate `bar` would reduce coverage of chained delegation.

## Test/Build Signals
Expected signal is successful auxiliary crate compilation.
