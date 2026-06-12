# Research: sources/rust/tests/ui/delegation/auxiliary/fn-header-aux.rs

## Purpose
This auxiliary crate provides reusable functions with varied function headers for delegation tests.

## Important APIs/Data Structures
It exports `unsafe_fn_extern`, `extern_fn_extern`, C-variadic `variadic_fn_extern`, `const_fn_extern`, and `async_fn_extern`.

## Control Flow
All functions have empty bodies. They exist to preserve signature metadata when re-exported through `reuse`.

## Dependencies
The crate uses edition 2018 and `#![feature(c_variadic)]`.

## Integration Points
It is used by delegation UI tests to verify that `unsafe`, ABI, variadic, `const`, and `async` headers are preserved or rejected correctly.

## Risks
Changing signatures would alter downstream diagnostics and type assertions.

## Test/Build Signals
Expected signal is successful auxiliary build; downstream tests determine whether each header form passes or errors.
