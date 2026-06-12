# Research: sources/rust-clippy/clippy_lints/src/matches/match_same_arms.rs

## Purpose
Detects match arms with equivalent bodies and suggests merging patterns where doing so will not change semantics. It must account for arm ordering because earlier patterns can shadow later ones.

## Important APIs/Data Structures
The main entry point is `check`. Core structures include `NormalizedPat` and range/overlap helpers for deciding whether patterns can move. It uses `SpanlessEq`, `hash_expr`, HIR maps/sets, `DroplessArena`, and rustc type information.

## Control Flow
The lint normalizes patterns, computes forward and backward blocking indexes based on overlap, then searches for arms with equal body hashes and semantically equivalent expressions. When safe, it emits a multipart suggestion merging patterns with `|` and removing the duplicate arm.

## Dependencies
Depends on `clippy_utils` expression hashing/equality, span range helpers, lint allowance helpers, and search utilities. It uses rustc HIR, typeck results, lint context, and non-exhaustive pattern metadata.

## Integration Points
Called by `matches/mod.rs` under `MATCH_SAME_ARMS`. It coordinates with match comments and cfg-arm detection performed in the parent pass to avoid destructive suggestions.

## Risks
Pattern overlap, guards, bindings, and non-exhaustive enums are the high-risk areas. Incorrect movement can change which arm runs or how bindings map into identical-looking bodies.

## Test/Build Signals
Tests should cover adjacent and non-adjacent same bodies, binding name/type matching, guarded arms, ranges, enum variants, comments, cfg arms, and non-exhaustive omissions. Build sensitivity is high around HIR pattern variants and rustc exhaustiveness-related APIs.
