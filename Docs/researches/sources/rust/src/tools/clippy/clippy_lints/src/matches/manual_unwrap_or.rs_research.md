# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/manual_unwrap_or.rs

## Purpose
Detects manual `unwrap_or` and `unwrap_or_default` patterns for `Option` and `Result` matches or if-let expressions.

## Important APIs/Data Structures
Exports `check_match` and `check_if_let`. Important helpers are `get_some`, `get_none`, `get_some_and_none_bodies`, `handle`, `find_type_name`, and `safe_to_move_scrutinee`.

## Control Flow
The module finds `Some(x)` or `Ok(x)` arms whose body returns the bound value and a `None` or `Err` arm providing a fallback. `handle` requires both branch bodies to have the same non-adjusted type and confirms the scrutinee can be moved safely. If the fallback is default-equivalent and both relevant types implement `Default`, it suggests `.unwrap_or_default()`. Otherwise, for constant fallbacks, it suggests `.unwrap_or(fallback)`.

## Dependencies
Uses constant evaluation, trait implementation checks, default-equivalence helpers, type certainty checks, local-use-after-expression analysis, comment detection, source reindentation, and parent lints `MANUAL_UNWRAP_OR` and `MANUAL_UNWRAP_OR_DEFAULT`.

## Integration Points
Part of the `matches` lint family. It respects whether `MANUAL_UNWRAP_OR_DEFAULT` is allowed before choosing between default and explicit fallback diagnostics.

## Risks
Moving non-Copy `Result` scrutinees can invalidate later use, so `safe_to_move_scrutinee` is essential. Type inference around `None` and uncertain expression types can prevent automatic suggestions.

## Test/Build Signals
Tests should include Option and Result forms, default and constant fallback bodies, non-Copy Result later use, explicit `None`, uncertain types, comments, if-let and match forms, and branch type mismatches.
