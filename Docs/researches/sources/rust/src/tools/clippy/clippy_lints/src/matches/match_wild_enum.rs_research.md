# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_wild_enum.rs

## Purpose
Warns when enum matches use a wildcard arm where explicit remaining variants would make future enum changes clearer; separately handles the single-missing-variant pedantic lint and the broader restriction lint.

## Important APIs/Data Structures
Exports `check`. Internal helpers include `CommonPrefixSearcher` for variant path rendering and `is_hidden` for `#[doc(hidden)]` variant filtering.

## Control Flow
The checker determines whether the scrutinee type is an enum, collects explicitly matched variants across arms and or-patterns, identifies wildcard arms, filters hidden/non-refutable situations, computes missing visible variants, and emits either single-variant or wildcard-enum diagnostics with multipart suggestions.

## Dependencies
Uses `clippy_utils` pattern recursion/refutability/source span helpers, rustc HIR patterns and enum variant definitions, type checking data, and lint constants `MATCH_WILDCARD_FOR_SINGLE_VARIANTS` and `WILDCARD_ENUM_MATCH_ARM`.

## Integration Points
Called for normal, non-macro, cfg-free matches by the `Matches` pass. It depends on exhaustive source spans because suggestions insert explicit variant arms near the wildcard arm.

## Risks
Path reconstruction for variants outside scope is a known weak point. Non-exhaustive enums, hidden variants, guards, and or-patterns can make explicit replacement either noisy or semantically incomplete.

## Test/Build Signals
Requires UI coverage for local and imported enums, single vs multiple omitted variants, tuple/struct/unit variants, hidden variants, wildcard placement, references, and or-patterns.
