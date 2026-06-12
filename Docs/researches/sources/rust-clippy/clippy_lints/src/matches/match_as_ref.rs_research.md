# Research: sources/rust-clippy/clippy_lints/src/matches/match_as_ref.rs

## Purpose
Detects matches that manually convert `Option<T>` to `Option<&T>` or `Option<&mut T>` and suggests `as_ref()` or `as_mut()`. The canonical pattern is `Some(ref v) => Some(v), None => None`.

## Important APIs/Data Structures
The entry point is `check`. `as_ref_some_arm` recognizes the `Some(ref v)` or `Some(ref mut v)` arm. It uses HIR `Arm`, `Expr`, `PatKind`, rustc `Mutability`, and `clippy_utils` option-pattern helpers.

## Control Flow
The check requires exactly two arms, one `Some` ref-binding arm, and one `None` arm. It determines the method from the binding mutability, checks expected coercions, then emits a replacement for the whole match using the scrutinee snippet and either `.as_ref()` or `.as_mut()`.

## Dependencies
Depends on `clippy_utils` diagnostics, source snippets, `Sugg`, option matching, and type utilities. Rustc HIR supplies pattern shapes and type information for mutability/coercion decisions.

## Integration Points
Called from `matches/mod.rs` as part of match-expression analysis under the `MATCH_AS_REF` lint. It runs alongside other match simplification lints after the main pass classifies a normal `match`.

## Risks
Suggestion correctness depends on preserving mutability and type coercion. The code avoids overconfident fixes where `as_mut` would be coerced to an immutable reference and emits notes where applicable.

## Test/Build Signals
Useful tests include immutable/mutable references, coercions to `Option<&T>`, non-`Some`/`None` arms, comments, and macro spans. Build sensitivity is mainly HIR pattern representation and `Option` helper behavior.
