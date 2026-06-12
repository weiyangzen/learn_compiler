# Research: sources/rust/src/tools/clippy/clippy_lints/src/assigning_clones.rs

## Purpose
This file implements `ASSIGNING_CLONES`, warning when assignment from `clone()` or `to_owned()` could use explicit `clone_from` or `clone_into` implementations.

## Important APIs/Data Structures
`AssigningClones` stores `Msrv`. `CloneTrait` distinguishes `Clone` and `ToOwned`, and `CallKind` distinguishes method and UFCS calls. `clone_source_borrows_from_dest` uses MIR borrower analysis, and `build_sugg` constructs replacement code.

## Control Flow
`check_expr` matches assignments whose RHS is `clone` or `to_owned`, rejects macros, tests trait parent and MSRV, resolves the called instance and impl, verifies the optimized method is explicitly implemented, avoids derived impls, self-implementation contexts, tests, uninitialized locals, and borrow conflicts. It then emits a replacement suggestion.

## Dependencies
It depends on Clippy MIR borrower utilities, diagnostics, MSRV, result/path helpers, suggestions, initialization/test helpers, rustc HIR, MIR, type instance resolution, spans, and syntax contexts.

## Integration Points
The lint runs as a late pass with type and MIR information. It integrates with `Clone`, `ToOwned`, and MSRV for `clone_into`.

## Risks
The implementation is intentionally conservative around borrow conflicts and uninitialized locals. Suggestion generation is complex for deref, references, method versus UFCS syntax, and auto-adjustments. MIR shape changes could affect `clone_source_borrows_from_dest`.

## Test/Build Signals
Tests should cover `clone`, `to_owned`, method and UFCS calls, deref LHS, custom versus derived impls, borrow-from-destination cases, test-code suppression, and MSRV behavior.
