# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/expander/matcher.rs

## Purpose
This file implements the macro-by-example matcher for `macro_rules` and unstable declarative macros. It ports rustc's NFA-style matcher: the code advances a set of possible matcher positions through an input token tree, handles repetition epsilon transitions, delegates Rust fragment parsing to the parser crate, and returns matched metavariable bindings plus recoverable expansion errors.

## Important APIs and data structures
- `match_(db, pattern, input) -> Match` is the entry point used by macro expansion. It wraps `match_loop`, then counts bound variables recursively.
- `Match` stores `Bindings`, first `ExpandError`, error count, unmatched top-level token trees, and total bound count. This lets arm selection compare partial failures.
- `BindingKind`, `BindingsIdx`, `LinkNode`, and `BindingsBuilder` form a persistent-ish binding builder. Copies share parent link nodes when vectors are large, which is important because NFA states fork often.
- `MatchState` is one NFA thread. It stores current `OpDelimitedIter`, subtree stack, repetition parent (`up`), separator metadata, binding index, cached metavariable parse result, and an error flag.
- `OpDelimitedIter` wraps `MetaTemplate` iteration with synthetic open/close delimiter positions for delimited subtrees.
- `match_meta_var` maps each `MetaVarKind` to either token-level matching (`ident`, `tt`, `lifetime`, `literal`) or parser-prefix matching (`expr`, `ty`, `pat`, `stmt`, etc.).

## Control flow
`match_loop` initializes one `MatchState` at the start of the pattern and repeatedly calls `match_loop_inner`. The inner loop drains `cur_items`, applying epsilon transitions for repetitions, descending into subtrees, classifying states as waiting for ordinary tokens (`next_items`), EOF (`eof_items`), black-box Rust parser fragments (`bb_items`), or error recovery (`error_items`).

When ordinary tokens match, `match_loop` advances the input iterator or descends into nested token-tree iterators. When a single black-box parser state remains, the cached `meta_result` advances the input by the parsed fragment and pushes a binding. EOF succeeds only when exactly one EOF state remains; otherwise the best recovery binding is used and an error is recorded.

## Dependencies
The matcher depends on `tt::iter::TtIter` and `TtElement` for token-tree traversal, `smallvec` for compact state queues, `intern` symbols for metavariable names, `parser::PrefixEntryPoint` through `expect_fragment`, and local macro AST types from `parser.rs` (`MetaTemplate`, `Op`, `RepeatKind`, `Separator`, `MetaVarKind`, `ExprKind`).

## Integration points
`DeclarativeMacro::expand` eventually calls this matcher through `expander::expand_rules`. The returned `Bindings` are consumed by `transcriber.rs`. `match_meta_var` is the key bridge to the rust-analyzer parser crate, translating macro fragment specifiers into prefix parses over token-tree input.

## Risks
The NFA state machine has subtle ambiguity and recovery behavior. Risks include accepting ambiguous matcher states, losing better errors because only the first error is retained, incorrect repetition binding shape when optional or empty captures are involved, and divergence/performance blowups from state forking. The file also uses `meta_result` as a side channel to return advanced iterators for glued punctuations and separators, which is effective but fragile. Edition-specific `expr` versus `expr_2021` checks must stay aligned with Rust macro rules.

## Test/build signals
Direct coverage comes from `mbe/src/tests.rs`, especially expression-edition, literal, token mapping, and error recovery tests. Broader signals are rust-analyzer parser and macro expansion tests in dependent crates. A useful targeted command would be the crate's test suite for `mbe`, plus parser tests because `expect_fragment` behavior is part of matching correctness.
