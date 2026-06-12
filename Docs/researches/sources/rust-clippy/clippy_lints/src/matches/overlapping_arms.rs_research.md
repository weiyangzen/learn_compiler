# Research: sources/rust-clippy/clippy_lints/src/matches/overlapping_arms.rs

## Purpose
Detects overlapping range or literal match arms where a later pattern is partially or fully covered by an earlier unguarded arm. It helps identify unreachable or misleading match coverage.

## Important APIs/Data Structures
The entry point is `check`. Important helpers include `all_ranges` and range comparison types such as `SpannedRange` over `FullInt`. It uses HIR `Arm`, `PatKind::Range`, literal expression patterns, and rustc type bounds.

## Control Flow
The check collects integer-like ranges from unguarded arms, normalizing open-ended ranges using the scrutinee type bounds. It then compares ranges pairwise and emits a note when a later range overlaps a previous one.

## Dependencies
Uses `clippy_utils` diagnostics and constant/range evaluation helpers. Rustc HIR/type APIs provide pattern literals, range endpoints, integer type limits, and spans.

## Integration Points
Called from `matches/mod.rs` under `MATCH_OVERLAPPING_ARM` for match expressions. It is independent of suggestion-producing simplification lints and mainly emits explanatory diagnostics.

## Risks
Range endpoint normalization can be wrong if constant evaluation or type bounds are mishandled. Guarded arms are skipped because guards affect reachability.

## Test/Build Signals
Tests should cover inclusive/exclusive/open ranges, signed and unsigned integer bounds, literal patterns, guarded arms, non-integer patterns, full overlap, partial overlap, and arm-order cases.
