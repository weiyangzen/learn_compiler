# Research: sources/rust/tests/ui/delegation/fn-header.rs

## Purpose
This check-pass test verifies that delegated functions preserve `unsafe`, ABI, `const`, and `async` headers for local and external functions.

## Important APIs/Data Structures
Local module `to_reuse` defines unsafe, extern C, const, and async functions. Auxiliary crate `fn_header_aux` provides corresponding external functions. All are delegated at module scope.

## Control Flow
`const_check()` calls delegated const functions. `async_check()` awaits delegated async functions. `main()` calls unsafe functions inside an unsafe block, calls extern functions, and checks extern function pointer types.

## Dependencies
It uses edition 2018, `c_variadic`, `fn_delegation`, `deny(unused_unsafe)`, and the auxiliary crate.

## Integration Points
The test validates function header propagation through delegation and interacts with const/async checking.

## Risks
Header loss would surface as type mismatch, const-call failure, async await failure, or unused unsafe diagnostics.

## Test/Build Signals
Expected signal is check-pass with no unused unsafe warnings or signature mismatches.
