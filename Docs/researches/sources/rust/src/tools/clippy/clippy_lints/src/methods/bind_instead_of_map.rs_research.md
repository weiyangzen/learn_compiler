# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/bind_instead_of_map.rs

## Purpose
Detects `Option::and_then` or `Result::and_then` closures that just wrap their output in `Some`/`Ok`, where `map` is clearer.

## Important APIs/Data Structures
`check` inspects the receiver type, method name, closure body, and configured MSRV before emitting `BIND_INSTEAD_OF_MAP` or related diagnostics.

## Control Flow
It classifies the method call, peels closure blocks, verifies the body constructor matches the receiver family, then suggests replacing `and_then` with `map` and dropping the wrapper.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
