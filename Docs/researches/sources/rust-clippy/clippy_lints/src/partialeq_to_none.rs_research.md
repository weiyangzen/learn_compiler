# Research: sources/rust-clippy/clippy_lints/src/partialeq_to_none.rs

## Purpose
Suggests `is_none()` or `is_some()` instead of comparing an `Option` value to literal `None`.

## Important APIs/Data Structures
Defines `PARTIALEQ_TO_NONE` and `PartialeqToNone`.

## Control Flow
The pass skips expansions, matches binary `==` or `!=`, identifies exactly one literal `Option::None` side and one `Option`-typed side, peels refs and deref operators, and suggests an inherent method call on the scrutinee.

## Dependencies
Uses `MaybeDef`, `MaybeQPath`, lang item `OptionNone`, diagnostic item `Option`, `peel_hir_expr_refs`, `peel_ref_operators`, and `Sugg`.

## Integration Points
Standalone late lint pass.

## Risks
Only equality and inequality are linted because ordering comparisons with `None` have distinct semantics. Macro-expanded `None` is skipped.

## Test/Build Signals
Tests should include `== None`, `!= None`, reversed operands, references, deref operators, non-Option comparisons, ordering comparisons, and macro exclusions.
