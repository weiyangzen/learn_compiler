# Research: sources/rust/src/tools/clippy/clippy_lints/src/mut_mut.rs

## Purpose
Implements `MUT_MUT`, warning on redundant or confusing double mutable references in types and expressions.

## Important APIs/Data Structures
`MutMut` stores `seen_tys` to suppress repeated reports on nested reference-type chains. `MutVisitor` walks blocks looking for expression-level `&mut &mut` and mutable reborrows.

## Control Flow
`check_ty` detects `&mut &mut T`, records nested type IDs, and suggests removing extra mutable references, handling longer chains together. `check_block` runs `MutVisitor`. The visitor skips external macros, avoids for-loop desugaring internals, detects nested mutable address-of expressions, and suggests `&mut *x` for borrowing a mutable reference.

## Dependencies
Uses HIR visitors, type checking, higher-level for-loop recognition, `Sugg`, snippets with applicability, `FxHashSet`, and diagnostics.

## Integration Points
Registered with `impl_lint_pass!(MutMut => [MUT_MUT])` as a late pass over types and blocks.

## Risks
Suggestions around reborrowing depend on type sizing and expression context. Macro context equality is important to avoid editing across expansion boundaries. Long chains require suppressing duplicate inner reports.

## Test/Build Signals
Tests should cover type aliases/signatures, expressions, longer `&mut` chains, reborrow suggestions, unsized targets, for loops, macros, nested blocks, and cases with differing syntax contexts.
