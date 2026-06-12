# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/into_iter_on_ref.rs

## Purpose
Warns when `into_iter` is called on a reference and behaves like `iter` or `iter_mut`.

## Important APIs/Data Structures
`check` examines receiver reference mutability and method resolution.

## Control Flow
It identifies `.into_iter()` on `&T` or `&mut T`, determines whether `iter` or `iter_mut` is equivalent, and suggests the clearer method.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
