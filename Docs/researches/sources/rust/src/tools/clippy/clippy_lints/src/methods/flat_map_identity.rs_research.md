# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/flat_map_identity.rs

## Purpose
Suggests `.flatten()` for `flat_map(identity)` or equivalent identity closures.

## Important APIs/Data Structures
`check` resolves the `flat_map` argument against identity-like functions.

## Control Flow
It validates that the flat-map closure just returns its input and rewrites to `flatten()`.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
