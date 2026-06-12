# Research: sources/rust-clippy/clippy_lints/src/matches/match_wild_enum.rs

## Purpose
Warns when a wildcard arm in an enum match hides known or future enum variants. It has a stricter lint for wildcards covering a single remaining variant and a broader lint for wildcard enum arms.

## Important APIs/Data Structures
The entry point is `check`. Important helpers/data structures include `CommonPrefixSearcher`, `is_hidden`, `VariantDef`, and missing-variant accumulation. It uses HIR `Arm`, `PatKind`, `QPath`, `Ty`, and rustc ADT metadata.

## Control Flow
The check verifies the scrutinee is a non-`Option`/`Result` enum, finds wildcard or binding wildcard arms, then computes variants not explicitly covered by unguarded, irrefutable variant patterns. It formats suggestions for missing variants using a common path prefix and emits either a single-variant replacement or a broader diagnostic.

## Dependencies
Depends on `clippy_utils` diagnostics, pattern peeling, refutability checks, or-pattern recursion, and span text helpers. Rustc type and definition APIs provide enum variants, constructor kinds, visibility, and non-exhaustive/hidden metadata.

## Integration Points
Dispatched by `matches/mod.rs` under `MATCH_WILDCARD_FOR_SINGLE_VARIANTS` and `WILDCARD_ENUM_MATCH_ARM`. It intentionally excludes `Option` and `Result`, which have dedicated lints.

## Risks
Guarded arms are conservatively treated as not exhaustively covering variants. External hidden and non-exhaustive variants affect whether suggestions are safe or complete.

## Test/Build Signals
Tests should include tuple/unit/struct variants, qualified paths, guarded arms, or-patterns, hidden external variants, non-exhaustive enums, binding wildcards, and local versus external enums.
