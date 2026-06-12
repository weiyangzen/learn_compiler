# Research: sources/rust-clippy/clippy_utils/src/qualify_min_const_fn.rs

## Purpose
This file checks whether a MIR body satisfies Clippy's minimum stable `const fn` rules for a given MSRV. It is migrated rustc logic and intentionally mirrors old const-qualification behavior with Clippy-specific MSRV handling.

## Important APIs/data structures
`McfResult` is `Result<(), (Span, Cow<'static, str>)>` and carries the first rejection span/message. Public APIs are `is_min_const_fn` and `is_stable_const_fn`. Internal checkers cover types, rvalues, statements, operands, places, terminators, and const destructibility.

## Control flow
`is_min_const_fn` checks all local declarations, trait bounds, explicit return type, and then every non-cleanup basic block. Statement and terminator checks recursively validate places and operands. Calls are resolved through `Instance::try_resolve`, require stable const functions under the current MSRV, and reject `transmute` in const fn. Type checks reject unstable mutable references, `impl Trait`, function pointers, and non-`Sized` dynamic bounds when the relevant feature is not stabilized.

## Dependencies
The file relies heavily on `rustc_middle::mir`, `rustc_middle::ty`, trait selection, const-eval `ConstCx`, HIR stability data, and `crate::msrvs`. It uses `LateContext` for type context, feature checks, typing environment, and stability lookup.

## Integration points
Clippy lints that need to decide whether a function could be considered a stable const fn call into this module. `is_stable_const_fn` bridges rustc const-stability metadata with Clippy's MSRV model, including trait-associated const stability.

## Risks
The code explicitly notes it may differ from current rustc behavior despite historical naming. MIR evolution can add statement, rvalue, cast, or terminator variants that need review. Generic instance resolution can fail or be ambiguous, and the current const-destruct check is a simplified `needs_drop`-based fallback.

## Test/build signals
There are no unit tests in the file. Strong signals are rustc API compilation, Clippy UI tests for MSRV-sensitive const lints, and any failures caused by new MIR variants becoming non-exhaustive or semantically unsupported.
