# Research: sources/rust/compiler/rustc_expand/src/mbe/macro_parser.rs

## Purpose

This file implements the token-tree matcher for macros-by-example. It converts a parsed matcher into a linear automaton-like representation and runs an NFA-style parser over macro invocation tokens, delegating fragment parsing such as `$e:expr` to the normal Rust parser.

## Important APIs and data structures

- `compute_locs(matcher)` lowers recursive `mbe::TokenTree` matchers into a flat `Vec<MatcherLoc>`.
- `MatcherLoc` represents flattened matcher units: literal tokens, delimiter markers, sequence starts/ends/separators, metavariable declarations, and EOF.
- `TtParser::parse_tt(parser, matcher, track)` attempts to match one rule and returns `NamedParseResult`.
- `ParseResult<T, F>` distinguishes `Success`, recoverable `Failure`, fatal-but-unreported `Error`, and already-reported `ErrorReported`.
- `NamedMatches` maps normalized metavariable identifiers to `NamedMatch`.
- `NamedMatch::{MatchedSeq, MatchedSingle}` stores nested repetition captures and parsed nonterminal captures.
- `Tracker` hooks are imported from `macro_rules.rs` so callers can collect diagnostics while the hot path can use `NoopTracker`.

## Control flow

`compute_locs` recursively flattens tokens. Delimiters become explicit open and close token entries, repetitions reserve a dummy slot that is later overwritten with a `MatcherLoc::Sequence`, and metavariable declarations receive monotonically increasing capture indexes.

`TtParser::parse_tt` initializes one matcher position at index zero, then repeatedly calls `parse_tt_inner`. `parse_tt_inner` drains `cur_mps`, applying epsilon transitions for delimiters and repetitions, comparing literal tokens with `token_name_eq`, queueing black-box parser work for metavariable declarations, and collecting possible EOF matches. Once the current thread set is empty, `parse_tt` either advances literal-token matches, invokes `Parser::parse_nonterminal` for exactly one black-box option, reports local ambiguity when several options remain, or fails the rule.

On exactly one EOF match, `nameize` consumes the capture vector and builds the named map used by transcription.

## Dependencies

The matcher depends on `rustc_ast::token`, `rustc_parse::parser::{Parser, ParseNtResult, token_descr}`, `rustc_span::{Ident, MacroRulesNormalizedIdent, Span}`, `rustc_data_structures::fx::FxHashMap`, and the local `mbe::TokenTree` and `KleeneOp` types.

## Integration points

`macro_rules.rs` constructs `MatcherLoc` vectors during `compile_declarative_macro` and uses `TtParser` in `try_match_macro`, `try_match_macro_attr`, and `try_match_macro_derive`. Successful `NamedMatches` are passed to `transcribe.rs`. `quoted.rs` calls `count_metavar_decls` while parsing repetition matchers so sequence metadata lines up with flattened capture indexes.

## Risks

The parser is performance-sensitive: `MatcherPos` is size-asserted, capture vectors are `Rc`-shared, and parser clones are avoided in callers through `Cow`. Repetition handling must maintain correct `MatchedSeq` nesting by `seq_depth`; off-by-one errors would surface as malformed captures or panics during transcription. Ambiguity detection is intentionally local and can reject matchers with multiple viable next parsing options. Token comparison ignores syntax context for identifiers and lifetimes but treats invisible delimiters conservatively, so hygiene or invisible delimiter changes can affect matcher compatibility.

## Test/build signals

Good tests exercise ambiguous macro invocations, repetitions with and without separators, nested repetition captures, doc comments in matcher position, forwarded fragments wrapped in invisible delimiters, and parser recovery paths that return `ErrorReported`. The source contains a 64-bit size assertion for `MatcherPos`, making layout changes an immediate build signal.
