# Research: sources/rust-clippy/clippy_lints/src/matches/manual_ok_err.rs

## Purpose
Detects manual conversions from `Result<T, E>` to `Option<T>` or `Option<E>` and suggests `.ok()` or `.err()`. It handles both `if let` and two-arm `match` forms that return `Some(binding)` for one variant and `None` for the other.

## Important APIs/Data Structures
The public entry points are `check_if_let` and `check_match`. Helpers include `is_ok_or_err`, `is_variant_or_wildcard`, `is_some_ident`, `is_none`, and `apply_lint`. The code works on HIR `Expr`, `Pat`, `Arm`, `QPath`, `LangItem::ResultErr`, `Ty`, and `Ident`.

## Control Flow
The checks first verify the surrounding expression has an `Option` result type, then recognize `Ok(x)` or `Err(x)` patterns and matching `Some(x)` bodies. The alternate arm must be `None`, or an accepted wildcard/variant pattern in match form. `apply_lint` builds the method call suggestion and inserts `.as_ref()` or `.as_mut()` when the scrutinee is a reference.

## Dependencies
Depends on `clippy_utils` for diagnostics, source snippets, option/result helpers, block peeling, type peeling, and comment detection. It uses rustc HIR/type APIs to resolve constructors and lang items.

## Integration Points
Called by the `matches` lint pass through the `MANUAL_OK_ERR` lint declared in `matches/mod.rs`. It shares result/option pattern recognition conventions with nearby manual utility lints.

## Risks
False positives are mainly controlled by requiring exact `Some(binding)` and `None` bodies. Suggestions become `MaybeIncorrect` when comments are inside the replaced expression, and else-if positions need block wrapping to preserve syntax.

## Test/Build Signals
Expected coverage should include `match`, `if let`, wildcard ordering, `Ok` versus `Err`, borrowed scrutinees, comments, and else-if suggestions. Build signals are normal Clippy UI tests plus rustc API compatibility for HIR pattern and lang-item resolution.
