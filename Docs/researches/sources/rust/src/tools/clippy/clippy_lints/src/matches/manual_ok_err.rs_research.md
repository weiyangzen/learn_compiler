# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/manual_ok_err.rs

## Purpose
Detects manual conversions from `Result<T, E>` to `Option<T>` or `Option<E>` and suggests `.ok()` or `.err()`.

## Important APIs/Data Structures
Exports `check_if_let` and `check_match` for the parent match lint. Helpers include `is_variant_or_wildcard`, `is_ok_or_err`, `is_some_ident`, `is_none`, and `apply_lint`.

## Control Flow
The if-let path checks for `Ok(x)` or `Err(x)` patterns returning `Some(x)` with an else `None`. The match path accepts two unguarded arms where one arm is `Ok(x)` or `Err(x)` returning `Some(x)` and the other is the opposite variant or wildcard returning `None`. `apply_lint` emits `scrutinee.ok()` or `.err()`, adding `.as_ref()` or `.as_mut()` when the scrutinee is a reference.

## Dependencies
Uses Option type argument extraction, Result lang-item resolution, HIR path/pattern matching, source indentation utilities, comment detection, and Clippy diagnostics.

## Integration Points
This module is invoked by the `matches` lint driver and emits the parent `MANUAL_OK_ERR` lint. It also handles else-if blockification to keep rewritten syntax valid.

## Risks
Wildcard matching is only accepted in positions that preserve semantics. Reference mutability prefixing must match the scrutinee type. Comments downgrade applicability.

## Test/Build Signals
Tests should include `.ok` and `.err`, match and if-let, wildcard arms, borrowed and mutably borrowed Results, type mismatches, comments, else-if contexts, guards, and non-Result patterns.
