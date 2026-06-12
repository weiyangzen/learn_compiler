# Research: sources/rust/compiler/rustc_expand/src/mbe/transcribe.rs

## Purpose

This file expands a matched macro RHS into an output `TokenStream`. It substitutes metavariables, repeats `$(...)` sequences according to matched capture shapes, evaluates meta-variable expressions, applies macro hygiene marks, and records span side-table information for diagnostics.

## Important APIs and data structures

- `transcribe(psess, interp, src, src_span, transparency, expand_id)` is the entry point.
- `TranscrCtx` holds the parse session, named matches, hygiene marker, traversal stack, repetition indexes, current result, and result stack.
- `Marker` caches syntax-context marking for spans.
- `Frame` and `FrameKind` represent active delimited bodies and sequence repetitions.
- `LockstepIterSize` encodes whether a RHS sequence length is unconstrained, constrained by a matched metavariable, or contradictory.
- Helpers include `transcribe_sequence`, `transcribe_metavar`, `transcribe_pnr`, `transcribe_metavar_expr`, `metavar_expr_concat`, `lookup_cur_matched`, and `count_repetitions`.

## Control flow

`transcribe` initializes a stack with the RHS delimiter and iteratively processes token trees. Delimited trees push a new frame and save the current result. Plain tokens are hygiene-marked and appended. `MetaVar` nodes look up the current capture based on active repetition indexes; if found as a single parsed nonterminal, `transcribe_pnr` converts it into appropriately invisible-delimited tokens. If not found, the variable is emitted back out with marked spans to support nested macro definitions.

Sequences call `transcribe_sequence`, which computes lockstep repetition length from all referenced matched variables. A constrained nonzero sequence pushes a sequence frame and updates `repeats`; empty `+` repetitions error. When a sequence frame finishes, the main loop either restarts it with a separator or pops it.

`MetaVarExpr` nodes expand to integer literals for count/index/len, no output for ignore, or a new identifier for concat. Concat pulls symbols from identifiers, literals, or token trees, NFC-normalizes the result, validates it as an identifier, and records it in the symbol gallery.

## Dependencies

This file depends on `rustc_ast` token/nonterminal representations, `rustc_parse::parser::ParseNtResult`, `rustc_parse::lexer::nfc_normalize`, `rustc_span` hygiene and metavar span side tables, `smallvec`, `FxHashMap`, local `macro_parser::NamedMatch`, local `metavar_expr` constants/types, and many structured diagnostics from `crate::errors`.

## Integration points

`macro_rules.rs` calls `transcribe` after `TtParser` successfully matches a rule for function-like, attr-like, and derive-like declarative macros. Its output then flows into `ParserAnyMacro` or directly back as tokens. It consumes `NamedMatch` shapes produced by `macro_parser.rs` and parsed RHS `mbe::TokenTree`s produced by `quoted.rs`. Diagnostics depend on `macro_check.rs` catching many definition-time mistakes earlier, but this file still handles invocation-dependent repetition errors.

## Risks

The stack-driven traversal is subtle: `result` and `result_stack` must be restored in the right order for nested delimiters and sequences. `lookup_cur_matched` assumes repetition indexes are valid for the matched shape; malformed matches would panic on `unwrap`. Hygiene marking is cached for performance and must preserve intended transparency. `maybe_use_metavar_location` trades span fidelity against collision behavior in a side table, so recursive or cross-crate macros can degrade diagnostics. Concat identifier generation is intentionally restrictive and must remain aligned with `metavar_expr.rs` parsing.

## Test/build signals

Tests should cover simple substitutions, nested repetitions, separators, zero-length `*`/`?` and invalid zero-length `+`, variables still repeating, mismatched repetition lengths, unknown metavars in nested macros, `count/index/len/ignore/concat`, raw identifier concat rejection, invisible delimiter wrapping for nonterminals, semicolon and spacing behavior, and diagnostics that rely on metavar span side-table entries.
