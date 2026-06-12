# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/wild_in_or_pats.rs

## Purpose
Reports or-pattern arms that combine `_` with other alternatives, because the wildcard already subsumes the rest.

## Important APIs/Data Structures
Exports `check(cx, expr, arms)`.

## Control Flow
The checker skips non-enum cases where non-exhaustiveness may matter, walks each arm pattern, finds `PatKind::Or` containing a wildcard and at least one other alternative, and emits a help diagnostic to use `_` alone.

## Dependencies
Uses `clippy_utils::is_wild`, `has_non_exhaustive_attr`, HIR pattern/arm types, type information for enums, and `WILDCARD_IN_OR_PATTERNS`.

## Integration Points
Called for non-macro matches before the cfg-sensitive normal-match block. It provides a simple readability diagnostic independent of body analysis.

## Risks
Non-exhaustive enum handling is conservative; incorrect type checks could flag useful future-proofing patterns. The lint intentionally gives help rather than an auto-fix in ambiguous source layouts.

## Test/Build Signals
Tests should include `_ | A`, nested or-patterns, non-exhaustive enums, non-enum scrutinees, and macro-expanded patterns.
