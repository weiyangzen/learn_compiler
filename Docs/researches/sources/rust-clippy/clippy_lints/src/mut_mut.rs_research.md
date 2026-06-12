# Research: sources/rust-clippy/clippy_lints/src/mut_mut.rs

## Purpose
Implements `MUT_MUT`, a pedantic lint for double mutable references in types and expressions, including `&mut &mut T` and mutable borrowing of an existing mutable reference where a reborrow is clearer.

## Important APIs/Data Structures
`MutMut` tracks `seen_tys: FxHashSet<HirId>` to suppress repeated reports for longer type chains. `MutVisitor` walks expression blocks for nested mutable borrows and reborrow opportunities.

## Control Flow
`check_ty` detects nested mutable reference types, skips external macros, collapses longer chains, records inner HIR IDs, and suggests removing extra `&mut` segments. `check_block` walks expressions. `MutVisitor` skips macro spans, avoids generated `for` loop internals, detects literal `&mut &mut ...` chains with context checks, and also detects `&mut x` where `x` is already a mutable reference to a sized referent, suggesting `&mut *x`.

## Dependencies
The lint depends on rustc HIR type and expression kinds, type checking for reference/sized detection, Clippy `higher::ForLoop`, `Sugg`, and snippet utilities.

## Integration Points
Registered with `impl_lint_pass!(MutMut => [MUT_MUT])`. It combines type-level and expression-level analysis in one pass.

## Risks
Suggestions for long mutable-reference chains are `MaybeIncorrect` because source reconstruction and reborrow semantics can be subtle. Context checks avoid macro/desugaring false positives, especially around `for` loops.

## Test/Build Signals
Tests should cover nested mutable reference types, longer chains, expression chains, reborrow suggestions, for-loop desugarings, macros, unsized referents, and immutable or mixed reference chains that should not lint.
