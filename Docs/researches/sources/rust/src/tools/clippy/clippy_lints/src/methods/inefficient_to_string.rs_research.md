# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/inefficient_to_string.rs

## Purpose
Finds `to_string` calls on values where `to_owned`, `clone`, or direct conversion is more efficient under the configured MSRV.

## Important APIs/Data Structures
`check` and `specializes_tostring` inspect receiver type, Display specialization, and MSRV.

## Control Flow
It peels references, checks whether the type specializes `ToString`, and suggests a cheaper conversion for string-like references.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
