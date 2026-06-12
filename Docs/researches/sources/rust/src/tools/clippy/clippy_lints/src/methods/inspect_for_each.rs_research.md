# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/inspect_for_each.rs

## Purpose
Warns when `.inspect(...).for_each(...)` is used where a single `for_each` closure would be clearer.

## Important APIs/Data Structures
`check` inspects adjacent iterator adapter calls.

## Control Flow
It detects `inspect` followed by terminal `for_each`, then suggests combining side effects into one `for_each` call.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
