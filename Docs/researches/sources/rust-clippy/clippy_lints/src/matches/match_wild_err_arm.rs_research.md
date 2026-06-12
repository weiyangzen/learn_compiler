# Research: sources/rust-clippy/clippy_lints/src/matches/match_wild_err_arm.rs

## Purpose
Warns when a `Result` match uses `Err(_)` or equivalent wildcard handling for all errors, because it discards potentially useful error information. The lint nudges code toward binding and using/logging the error.

## Important APIs/Data Structures
The module exposes a `check` function over match arms. It uses HIR `Arm`, `Pat`, `PatKind`, `QPath`, constructor resolution, and diagnostic spans. It recognizes `Err` tuple-struct patterns containing wildcard-like subpatterns.

## Control Flow
The check scans match arms for `Err(_)`-style patterns, excluding cases where the wildcard is acceptable or the error is otherwise bound. When found, it emits a diagnostic on the wildcard/error arm with guidance rather than a mechanical rewrite.

## Dependencies
Depends on `clippy_utils` diagnostics and pattern/path helpers. Rustc HIR and type checking are used to confirm that the matched constructor is the `Result::Err` variant.

## Integration Points
Called by `matches/mod.rs` under `MATCH_WILD_ERR_ARM` during ordinary match checking. It complements broader wildcard enum lints by focusing on `Result` errors.

## Risks
The lint is style/diagnostic oriented, so false positives can occur in intentionally ignored errors. It should avoid suggesting transformations that invent error handling behavior.

## Test/Build Signals
Tests should cover `Err(_)`, `Err(..)`-like wildcard patterns, bound errors, ignored errors with allow attributes, `Option`/custom enum lookalikes, and macro spans. Build sensitivity centers on rustc constructor resolution for `Result::Err`.
