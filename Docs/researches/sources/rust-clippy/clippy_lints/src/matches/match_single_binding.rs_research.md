# Research: sources/rust-clippy/clippy_lints/src/matches/match_single_binding.rs

## Purpose
Flags `match` expressions with a single binding arm that can be expressed as a `let` binding or direct block. It targets matches that add syntactic ceremony without actual branching.

## Important APIs/Data Structures
The module exposes a `check` function and uses HIR `Arm`, `Expr`, `Pat`, `PatKind`, and `MatchSource`. It relies on source snippets, indentation helpers, and applicability handling for rewrite construction.

## Control Flow
The check validates that the match has a single arm and no disqualifying conditions, then decides whether the pattern is a simple binding or a more complex destructuring pattern. It builds either a `let`-plus-body replacement or a direct body replacement while preserving expression context and indentation.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, span helpers, expression utilities, and lint allowance checks. Rustc HIR supplies match source information and parent node context.

## Integration Points
Dispatched from `matches/mod.rs` under `MATCH_SINGLE_BINDING` for ordinary match expressions. It runs near other simplification lints but is specific to one-arm matches.

## Risks
Temporary lifetime and drop-order changes are the main correctness risk. Suggestions must also avoid breaking expression-versus-statement contexts, comments, macro spans, and borrow-sensitive bindings.

## Test/Build Signals
Tests should include simple bindings, tuple/struct destructuring, expression contexts, statement contexts, temporaries, comments, and macro-generated matches. Build sensitivity is HIR match-source and parent-node APIs.
