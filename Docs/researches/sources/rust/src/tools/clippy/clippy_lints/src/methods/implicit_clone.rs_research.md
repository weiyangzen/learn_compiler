# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/implicit_clone.rs

## Purpose
Warns about clone-like methods such as `to_owned` on cloneable reference receivers where `.clone()` is more direct.

## Important APIs/Data Structures
Exports `check` and `is_clone_like` for shared method classification.

## Control Flow
It resolves the called method, checks receiver reference depth and Clone implementation, then suggests an explicit `clone` call when behavior matches.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
