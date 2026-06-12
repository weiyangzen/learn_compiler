# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/expander.rs

## Purpose
This module coordinates `macro_rules` expansion. It matches an invocation against candidate rules, selects the best applicable arm, transcribes matched bindings into output token trees, and defines the binding data model shared by matcher and transcriber submodules.

## Important APIs and Data Structures
`expand_rules` is the central function. It takes Salsa database access, parsed rules, input token tree, a span marker callback, macro call style, and call-site span, then returns an `ExpandResult<(tt::TopSubtree, MatchedArmIndex)>`. Internal data structures are `Bindings`, `Binding`, `Fragment`, and `TokensOrigin`. `Fragment` distinguishes empty, raw/AST token fragments, expression fragments, path fragments, and owned token trees.

## Control Flow
`expand_rules` iterates rules in order, skips rules with mismatched call style, and runs `matcher::match_`. If a match has no matcher error, it immediately tries `transcriber::transcribe`; a clean transcription returns success with that arm index. Otherwise it records the best fallback by fewer unmatched token trees and then more bound variables. If no clean arm exists, it transcribes the best fallback and combines matcher or transcription errors. If no rule was even style-compatible, it returns an empty subtree with `NoMatchingRule`.

## Dependencies
The module depends on private `matcher` and `transcriber` submodules, `intern::Symbol`, `rustc_hash::FxHashMap`, `span::Span`, token-tree types from `tt`, Salsa database access, and crate-level error/result and parser metadata types.

## Integration Points
The binding model is the contract between matching and transcription. Repetition handling stores nested bindings so transcriber code can select fragments with a nesting index stack. `MacroCallStyle` lets the same rule list support fn-like, attribute, or derive-style calls while preserving style filtering.

## Risks
Rule selection must balance rustc-like first-success behavior with useful error recovery. Changing fallback ordering can alter diagnostics and partial expansions. Fragment handling for expressions and paths is semantic: expression fragments are parenthesized to preserve precedence, and type-context paths may need fixups when transcribed into expression context. Binding nesting is central and easy to break for nested repetitions.

## Test/Build Signals
Tests live in surrounding MBE modules and benchmark coverage. Important signals are macro expansion regression tests, nested repetition cases, path/expr fragment tests, and the benchmark expansion hash when slow tests run.
