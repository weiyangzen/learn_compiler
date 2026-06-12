# Research: sources/rust/src/tools/clippy/clippy_lints/src/unused_unit.rs

## Purpose
This file implements `UNUSED_UNIT`, a style lint for needless unit return types and unit expressions.

## Important APIs/Data Structures
- `UnusedUnit` is both a late and early lint pass.
- `is_unit_ty`, `get_def`, and `lint_unneeded_unit_return` support type-span detection and suggestions.
- Late checks handle function signatures, returns/breaks, and `Fn` trait output constraints; early checks catch final `()` expressions still visible before macro expansion.

## Control Flow
The late function check warns on explicit `-> ()` outside closures, preserving cases where macro definition sites differ and avoiding Rust 2024 never-type fallback hazards. `check_expr` removes `return ()` or `break ()`. `check_poly_trait_ref` targets parenthesized `Fn(...) -> ()` style output constraints. The early block check detects final AST tuple expressions `()` in same-context blocks.

## Dependencies
It uses rustc AST and HIR passes, edition data, source span helpers for arrow removal, never/unit expression helpers, and diagnostic suggestion APIs.

## Integration Points
The mixed early/late implementation exists because some macro inputs are only visible pre-expansion. It integrates with rustc edition behavior and HIR function/trait-reference walking.

## Risks
Suggestions need careful span calculation around `->`, macro contexts, closures, and edition 2024 never-type fallback. The lint avoids closure signatures because explicit unit annotations can help inference and readability.

## Test/Build Signals
Tests should cover function signatures, closures, macro input blocks, return/break unit expressions, `Fn` trait output syntax, Rust 2024 never expressions, and proc-macro spans. Build failures may follow AST/HIR type or span API changes.
