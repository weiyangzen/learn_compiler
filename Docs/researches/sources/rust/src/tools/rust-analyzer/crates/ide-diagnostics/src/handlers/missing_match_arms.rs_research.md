# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/missing_match_arms.rs

## Purpose
This handler reports non-exhaustive `match` expressions.

## Important APIs/Data Structures
`missing_match_arms` consumes `hir::MissingMatchArms`, whose `uncovered_patterns` field is preformatted by HIR. The diagnostic uses rustc hard error `E0004`.

## Control Flow
The handler formats `missing match arm: ...`, points at the scrutinee expression, and marks the diagnostic stable. Exhaustiveness computation itself is not in this file.

## Dependencies
It depends on crate diagnostic helpers and the HIR missing-match payload.

## Integration Points
HIR match checking supplies uncovered-pattern summaries, including booleans, tuples, enum variants, references, diverging expressions, and bailout behavior. This renderer presents that result in IDE diagnostics.

## Risks
Message precision depends on HIR's exhaustiveness engine. Tests use coverage marks for bailout paths, so malformed or type-mismatched arms should avoid spurious missing-arm diagnostics.

## Test/Build Signals
The test suite is extensive: empty matches, tuples, booleans, nested tuples, enums, enum payloads, or-patterns, type mismatches with bailouts, malformed tuple enum arms, diverging expressions, and many regressions.
