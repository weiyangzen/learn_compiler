# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/clone_on_ref_ptr.rs

## Purpose
Warns about calling `.clone()` on reference-counted pointer contents in a style that hides pointer cloning intent.

## Important APIs/Data Structures
`check` identifies clone calls on `Rc`, `Arc`, and similar ref pointer types.

## Control Flow
It resolves the method receiver type, detects ref-counted pointer constructors, and suggests the explicit associated `clone` form.

## Dependencies
Depends on the methods lint pass calling this module with `LateContext`, HIR expressions, resolved method names, receiver/argument expressions, `clippy_utils` diagnostics/source/type helpers, and the lint constant imported from the parent `methods` module.

## Integration Points
This file is a focused method-lint implementation used by `clippy_lints::methods`. The parent method dispatcher supplies candidate method calls; this module performs shape/type checks and emits the final diagnostic or suggestion.

## Risks
The common risks are false positives from method-name matching without sufficient type resolution, suggestions that mishandle references or ownership, and source snippets from macro expansions that are not safely machine-applicable.

## Test/Build Signals
Relevant signals are Clippy UI tests for positive and negative method-chain examples, applicability annotations, macro-expanded code, MSRV-gated behavior when present, and rustc build compatibility for type-checking APIs.
