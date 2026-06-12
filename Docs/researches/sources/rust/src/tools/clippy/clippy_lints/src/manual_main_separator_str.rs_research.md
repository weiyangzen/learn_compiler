# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_main_separator_str.rs

## Purpose
Suggests `std::path::MAIN_SEPARATOR_STR` instead of allocating a string via `&std::path::MAIN_SEPARATOR.to_string()`.

## Important APIs/Data Structures
`MANUAL_MAIN_SEPARATOR_STR` is implemented by `ManualMainSeparatorStr { msrv }`. The lint works on HIR `ExprKind::MethodCall`, `ExprKind::Path`, `QPath::Resolved`, and type-adjusted references.

## Control Flow
`check_expr` peels references from the examined expression, then looks for a `to_string()` method call on the diagnostic const `path_main_separator`. It verifies the method belongs to `ToString`, the adjusted outer expression type is `&str`, and the configured MSRV supports `PATH_MAIN_SEPARATOR_STR`. It then replaces the full expression with `std::path::MAIN_SEPARATOR_STR`.

## Dependencies
Uses Clippy diagnostics, `peel_hir_expr_refs`, diagnostic item resolution, Rust HIR path resolution, adjusted type checks, and MSRV configuration.

## Integration Points
The lint is a standalone late expression pass. It relies on rustc diagnostic items for both the const and `ToString` method, making it robust against same-named user methods.

## Risks
It only handles the standard path separator const and immutable `&str` targets. It does not try to preserve custom imports or shorter paths, so the suggestion always uses the fully qualified `std::path::MAIN_SEPARATOR_STR`.

## Test/Build Signals
Tests should include direct and borrowed expressions, non-`&str` `String` uses that should not lint, custom `to_string` methods, MSRV gating, and macro-expanded expressions.
