# Research: sources/rust-clippy/clippy_lints/src/matches/mod.rs

## Purpose
Defines the `Matches` lint pass, declares the match-related Clippy lints, and dispatches HIR `match`, `if let`, and `while let` expressions to specialized modules.

## Important APIs/Data Structures
Key items are the lint declarations, `impl_lint_pass!(Matches => [...])`, `pub struct Matches`, `Matches::new`, and the `LateLintPass` implementation. Helper functions include `contains_cfg_arm` and `pat_contains_disallowed_or`.

## Control Flow
`check_expr` skips code from external macros, then classifies expressions as `match`, higher-level `if let`, or higher-level `while let`. It runs applicable sub-lints for try desugar, normal match forms, manual combinators, redundant pattern matching, significant-drop checks, and wildcard/reference/single-arm simplifications. It also detects comments around match arms so suggestions do not delete user comments unsafely.

## Dependencies
Depends on many sibling modules in `matches/`, `clippy_utils` higher-level HIR extractors, diagnostics, source/comment helpers, and rustc `LateLintPass` APIs. It also uses MSRV and configuration fields stored on `Matches`.

## Integration Points
This is the integration hub for all listed `matches/*.rs` files. It connects lint declarations to compiler traversal and controls ordering among overlapping lints.

## Risks
Ordering matters: two lints can target the same expression with incompatible suggestions. Comment/cfg detection and macro filtering are essential to avoid unsafe edits.

## Test/Build Signals
Build signals include successful lint registration and `LateLintPass` compilation. Tests should cover dispatch for normal matches, try desugar, if-let, while-let, cfg arms, comments, MSRV-gated behavior, and lint allow attributes.
