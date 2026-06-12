# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/get_unwrap.rs

## Purpose
Suggests direct indexing instead of `.get(index).unwrap()` on slice-like receivers where panic behavior is equivalent.

## Important APIs/Data Structures
`check` inspects unwrap calls whose receiver is a `get` call and uses `derefs_to_slice`.

## Control Flow
It extracts receiver and index snippets, verifies slice deref behavior, avoids unsuitable parent contexts, and suggests `receiver[index]`.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
