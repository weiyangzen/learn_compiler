# Research: sources/rust/compiler/rustc_expand/src/mbe/quoted.rs

## Purpose

This file converts compiler token streams from macro definitions into the internal `mbe::TokenTree` representation used by matcher validation, matching, and transcription. It distinguishes LHS pattern parsing from RHS body parsing, handles metavariable declarations and references, parses repetition syntax, and recognizes meta-variable expressions.

## Important APIs and data structures

- `RulePart::{Pattern, Body}` controls whether `$x:frag` declarations or `$x`/`${...}` references are expected.
- `parse_one_tt(input, part, sess, node_id, features, edition)` is the public single-tree entry point used by macro rule compilation.
- `parse` is the recursive stream-level parser.
- `parse_tree` converts one compiler token tree, possibly consuming following tokens for metavariables or repetitions.
- `parse_sep_and_kleene_op`, `parse_kleene_op`, and `kleene_op` parse `$(...)*`, `$(...)+`, `$(...)?`, and optional separators.
- `VALID_FRAGMENT_NAMES_MSG` supplies common fragment-specifier help text.

## Control flow

`parse` walks the input stream and delegates each tree to `parse_tree`. In pattern mode, a returned `MetaVar` must be followed by `: fragment`; the parser emits a missing or invalid fragment diagnostic and falls back to `TT` so later passes can continue. In body mode, metavars are references and no fragment specifier is consumed.

When `parse_tree` sees `$`, it inspects the next tree. A delimited group becomes either a meta-variable expression for `${...}` in body mode or a repetition sequence with parsed separator/operator. An identifier becomes `$crate` or a `MetaVar`. A second dollar is treated as escaped `$` in body mode and rejected in pattern mode. Other tokens produce an expected-identifier diagnostic. Delimited token trees recurse into `parse`.

## Dependencies

The file depends on `rustc_ast` tokens and token streams, `rustc_feature::Features`, `rustc_session::{Session, errors::feature_err}`, edition handling from `rustc_span`, pretty-printing via `pprust`, local `crate::errors`, `macro_parser::count_metavar_decls`, and `mbe` types such as `Delimited`, `SequenceRepetition`, `KleeneToken`, and `MetaVarExpr`.

## Integration points

`macro_rules.rs` uses `parse_one_tt` for every parsed macro rule component. The `num_captures` set on `SequenceRepetition` is later consumed by `macro_parser::compute_locs`. Parsed `MetaVarExpr` values are validated in `macro_check.rs` and expanded in `transcribe.rs`. Fragment names are converted through `NonterminalKind::from_symbol`, making this file sensitive to edition-specific fragment compatibility.

## Risks

Parsing depends on local lookahead after `$`, including a special path for skipped invisible delimiters. That area is marked by a FIXME and is likely sensitive to token stream representation changes. Feature gating for `${...}` and `${concat(...)}` occurs here, so parser acceptance and gate diagnostics must stay synchronized. Error recovery uses fallback token trees to keep compiling after diagnostics; bad fallbacks can cascade into confusing later errors. Pattern mode disallows `$$` and meta-variable expressions, so any future syntax using those forms needs coordinated changes.

## Test/build signals

Tests should cover valid and invalid fragment specifiers, `$crate`, missing `:frag`, `$` at EOF, escaped `$$`, `${count(...)}` and `${concat(...)}` feature gates, separators on `?` repetitions, bare or non-parenthesized repetition groups, invisible-delimiter cases, and edition-specific `expr_2021`/`pat_param` handling.
