# Research: sources/rust-clippy/clippy_lints/src/manual_assert_eq.rs

## Purpose
Implements `MANUAL_ASSERT_EQ`, suggesting `assert_eq!`, `assert_ne!`, `debug_assert_eq!`, or `debug_assert_ne!` when `assert!` wraps a plain equality comparison.

## Important APIs/Data Structures
`EqKind` models equality versus inequality and provides the macro-name postfix. The pass uses `find_assert_args`, `PanicCall`, `implements_trait`, and constant evaluation for conservative filtering.

## Control Flow
`check_expr` finds root assert/debug_assert macro calls, rejects const contexts, custom display/format messages, expanded comparisons, and operands lacking `Debug`. Raw pointers are ignored. For `!=`, it also skips cases where either side is a constant, because `assert_ne!` debug output is less useful there. It suggests inserting `_eq`/`_ne` after the macro name and replacing the comparison operator span with a comma.

## Dependencies
Depends on Rust diagnostic macro names, HIR binary expressions, type checking, trait implementation queries, source span walking, and `ConstEvalCtxt`.

## Integration Points
Standalone late lint over expressions; integrates with macro expansion APIs and Rust diagnostic items for `Debug`.

## Risks
The lint depends on precise span context alignment for multipart suggestions. It intentionally avoids custom messages and raw pointers, which can leave valid but less clear opportunities unlabeled.

## Test/Build Signals
Tests should cover `assert!`/`debug_assert!`, `==`/`!=`, const-context suppression, operands without `Debug`, raw pointers, constants in `!=`, and multipart suggestion spans.
