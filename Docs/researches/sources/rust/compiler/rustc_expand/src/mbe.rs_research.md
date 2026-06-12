# Research: sources/rust/compiler/rustc_expand/src/mbe.rs

## Purpose

`mbe.rs` is the root module for declarative macros, also called macro-by-example. It declares the MBE submodules and defines the internal token-tree representation used to parse, check, match, and transcribe `macro_rules!` and newer declarative `macro` definitions.

## Important APIs/Data Structures

- Public-to-crate submodules: `diagnostics` and `macro_rules`.
- Private submodules: `macro_check`, `macro_parser`, `metavar_expr`, `quoted`, and `transcribe`.
- `Delimited` stores the delimiter kind and nested `TokenTree` values for a delimited sequence, excluding explicit delimiter tokens.
- `SequenceRepetition` stores repeated token trees, optional separator token, Kleene operator, and number of captures in the sequence.
- `KleeneToken` stores a repetition operator plus its span.
- `KleeneOp` enumerates `ZeroOrMore`, `OneOrMore`, and `ZeroOrOne`.
- `TokenTree` is the MBE-specific token tree enum. It represents plain tokens, delimited trees, repetition sequences, `$var` metavariables, `$var:fragment` declarations, and `${...}` metavariable expressions.
- `TokenTree` helper methods include `is_delimited()`, `is_token()`, `span()`, `token()`, and `meta_vars()`.

## Control Flow

The file itself is mostly structural. Token streams from macro definitions are converted by submodules into this MBE-specific `TokenTree` form. Matchers use `MetaVarDecl` entries on the left-hand side, transcription uses `MetaVar` and `MetaVarExpr` on the right-hand side, and repetition is represented explicitly as `Sequence`.

`Delimited` keeps the delimiter metadata separate from the nested token tree vector. `SequenceRepetition` records both syntax and matching metadata, including `num_captures`, so parser and transcriber code can reason about repetition nesting and capture counts. `KleeneToken::new()` pairs a parsed operator with its span for diagnostics.

`TokenTree::span()` normalizes span access for diagnostics by returning token spans for leaf forms and entire delimiter spans for delimited, sequence, and metavariable-expression forms. `meta_vars()` recursively gathers metavariable identifiers from token trees and is used only in diagnostics.

## Dependencies

The file depends on `metavar_expr::MetaVarExpr`, `rustc_ast::token` types, `rustc_ast::tokenstream` delimiter span/spacing types, `rustc_macros` encoding derives, and `rustc_span` identifiers and spans. Its submodules provide the actual parser, checker, diagnostics, quote conversion, macro_rules integration, and transcription behavior.

## Integration Points

- `mbe::macro_rules` is re-exported by `lib.rs` and consumed by `base.rs` and `expand.rs` as macro expansion implementations.
- `mbe::diagnostics` is used by macro_rules matching and by `expand.rs` for fragment parse annotations.
- `macro_parser` consumes matcher `TokenTree` values to match invocations and produce named captures.
- `transcribe` consumes RHS `TokenTree` values to produce output token streams.
- `macro_check` validates binders, repetitions, and metavariable usage using these tree shapes.
- `metavar_expr` supplies the parsed form for `${...}` entries.

## Risks

- `TokenTree` is encodable/decodable, so representation changes may affect metadata or incremental caches.
- Spacing is deliberately absent from `TokenTree::Token`; transcription must preserve or reconstruct spacing rules elsewhere.
- `Delimited` omits explicit delimiter tokens. Code that needs exact delimiter spans must use `DelimSpan` rather than searching nested tokens.
- Repetition metadata such as `num_captures` must stay correct or matcher/transcriber depth logic will fail.
- `meta_vars()` ignores `MetaVarExpr`, so diagnostics that require variables inside metavariable expressions need separate handling.

## Test/Build Signals

- Macro_rules UI tests for matching, nested repetition, optional repetition, separators, fragment specifiers, and metavariable expressions exercise these structures.
- Serialization/incremental tests can catch incompatible encoding changes.
- Diagnostics tests for typo suggestions and repetition errors indirectly validate `span()` and `meta_vars()`.
- Compiler build failures in `macro_parser`, `quoted`, or `transcribe` indicate enum/field shape changes were not propagated.
