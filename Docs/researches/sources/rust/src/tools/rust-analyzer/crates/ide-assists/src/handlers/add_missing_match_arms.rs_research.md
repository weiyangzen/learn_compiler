# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_missing_match_arms.rs

## Purpose
This handler adds missing arms to a `match` expression over booleans, enums, tuples of enums/bools, and arrays of enum/bool values. It can replace trivial wildcard arms, add catch-all arms for non-exhaustive or hidden variants, and produce snippet placeholders for inserted expressions.

## Important APIs/Data Structures
`add_missing_match_arms` is the handler. `ArmsEdit` owns edit operations over a match arm list: removing trivial wildcard arms, adding a comma after the last arm, and appending new arms with indentation. `ExtendedEnum` abstracts booleans and enums, while `ExtendedVariant` abstracts boolean literals and enum variants, including `Self::Variant` rendering when configured. Resolver helpers identify enum-like scrutinee shapes. `build_pat` constructs AST patterns for unit, tuple, and record variants.

## Control Flow
The handler finds a match expression and validates cursor placement in an empty arm list, after the last arm, on a trivial arm, or outside the original arm-list range. It collects existing top-level patterns, ignoring guarded arms and top-level wildcard patterns for expansion. It resolves the scrutinee as a single enum/bool, tuple, or array; computes missing patterns; enforces a 256-arm threshold for Cartesian products; accounts for hidden/non-exhaustive variants; builds a label; and registers an edit. The edit creates missing arms, optionally appends `_`, removes empty wildcard arms, fixes comma placement, appends arms, and adds snippet annotations.

## Dependencies
It depends on HIR enum/type/attribute/path APIs, `FamousDefs` for `Option`, syntax factory/editor APIs, `itertools` Cartesian products, name suggestion helpers, path-to-AST helpers, and local utilities for default expressions and pattern matching.

## Integration Points
The assist registers `AssistId::quick_fix("add_missing_match_arms")`. It integrates with HIR type inference, import/path configuration from `AssistConfig`, `prefer_self_ty`, expression-fill defaults, snippet support, macro original ranges, and rust-analyzer diagnostics for inexhaustive matches.

## Risks
Pattern coverage is intentionally approximate; `does_pat_match_variant` notes that match-check diagnostics would be more complete. Cartesian expansion can still be large, so thresholds are critical. Original-range editing in macro contexts is delicate. Hidden and non-exhaustive handling must avoid exposing inaccessible variants while still making code exhaustive.

## Test/Build Signals
The local test suite is very broad and uses `check_assist`, `check_assist_not_applicable`, `check_assist_target`, unresolved checks, label checks, and config-specific checks. It covers booleans, enums, `Option` ordering, tuples, arrays, hidden/doc-hidden variants, non-exhaustive enums, wildcard replacement, guards, path preferences, `Self` preference, macro ranges, snippet placement, arm thresholds, and many non-applicability cases.
