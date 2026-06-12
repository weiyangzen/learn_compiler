# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/matching.rs

## Purpose
This file implements the core AST matcher for SSR. Given a resolved pattern and a candidate syntax node, it decides whether they match and records placeholder bindings, ignored comments, UFCS/method-call metadata, nested match containers, and template path renderings needed for replacement.

## Important APIs/data structures
`Match` records the matched `FileRange`, `SyntaxNode`, placeholder values, ignored comments, rule index, depth, and rendered template paths. `PlaceholderMatch` stores placeholder range, nested `SsrMatches`, autoderef count, and autoref kind. `MatchFailed` optionally carries a debug reason. `get_match` is the crate-internal entry point. `Matcher` holds `Semantics`, optional macro restrict range, and the `ResolvedRule`. `Phase` splits matching into a cheap first pass and a recording second pass.

## Control flow
`Matcher::try_match` first checks the pattern against the code without mutating match state, validates the original source range, initializes `Match`, repeats matching while recording placeholders/comments, computes match depth, and renders template paths if needed. `attempt_match_node` handles placeholders, UFCS-to-method matching, exact kind checks, and special cases for record field lists, token trees, and paths. Sequence matching skips trivia, tolerates trailing commas, and records comments. Path matching compares semantic resolution in the second phase. Token tree matching lets macro placeholders consume token sequences until the next pattern token. UFCS matching compares resolved functions and records receiver autoderef/autoref information.

## Dependencies
The matcher depends on `hir` semantics, type/autoderef APIs, method resolution, path rendering, and crate display targets. It uses `syntax` AST/token kinds extensively and `ide_db::FxHashMap`. It consumes parsed placeholder constraints and resolved rule/path/UFCS data from `parsing.rs` and `resolving.rs`.

## Integration points
`search.rs` calls `get_match` for every candidate node. `replacing.rs` consumes placeholder ranges, nested matches, ignored comments, autoderef/autoref data, and rendered template paths from `Match`. `lib.rs` debug APIs enable thread-local failure-reason recording for selected snippets.

## Risks
Two-phase matching must keep first and second pass logic identical; any divergence can create missed or inconsistent captures. Semantic path matching only runs in the recording phase for performance, so resolution failures are debug-sensitive. Token-tree placeholder matching is delimiter-token based and can be ambiguous. UFCS/method/autoref handling depends on type inference and may fail in incomplete code. The thread-local failure reason flag must be reset correctly.

## Test/build signals
The local `parse_match_replace` unit test covers a basic end-to-end parse, match, placeholder capture, edit generation, and text application. Additional build signal comes from this module compiling against `resolving.rs`, `parsing.rs`, `search.rs`, and `replacing.rs` contracts.
