# Research: sources/rust/compiler/rustc_expand/src/mbe/macro_rules.rs

## Purpose

This file compiles declarative macro definitions into syntax extensions and expands function-like, attribute-like, and derive-like macro rules. It coordinates rule parsing, matcher validation, invocation matching, RHS transcription, diagnostics, trace output, and follow-set checks for future-compatible macro matchers.

## Important APIs and data structures

- `compile_declarative_macro` parses an `ast::MacroDef` into a `SyntaxExtension`.
- `MacroRule` has `Func`, `Attr`, and `Derive` variants, each storing flattened matcher locations and an RHS `mbe::TokenTree`.
- `MacroRulesMacroExpander` stores macro metadata, rule list, supported `MacroKinds`, transparency, and unmatched-argument diagnostics.
- `ParserAnyMacro` wraps transcribed tokens and later parses them as the requested `AstFragmentKind`.
- `try_match_macro`, `try_match_macro_attr`, and `try_match_macro_derive` run `TtParser` over candidate arms.
- `Tracker` and `NoopTracker` let matching report extra diagnostic detail without overhead in normal expansion.
- `FirstSets`, `TokenSet`, `TtHandle`, and `check_matcher_core` implement matcher follow-set validation.

## Control flow

`compile_declarative_macro` creates a parser over the macro body, then loops over rules. It recognizes optional `unsafe`, `attr`, and `derive` rule prefixes, parses LHS/args and RHS token trees through `quoted::parse_one_tt`, validates LHS/RHS shape, calls `check_meta_variables`, lowers matchers with `compute_locs`, and stores `MacroRule` entries. If any rule has a hard error, it returns a dummy bang extension; otherwise it builds a `MacroRulesMacroExpander`.

At expansion time, `expand_macro`, `expand_macro_attr`, or `expand_derive` tries matching candidate rules. On success, the selected RHS is transcribed with `transcribe`, macro tracing records before/after token strings when enabled, local rule usage is recorded in the resolver, and the result is either parsed later through `ParserAnyMacro` or returned as a `TokenStream`. On failure without prior diagnostics, callers retry through `failed_to_match_macro` for better user-facing errors.

Matcher validation runs separately through `check_lhs`, `check_lhs_no_empty_seq`, and `check_matcher_core`. The follow-set pass computes FIRST sets, then rejects fragments followed by tokens that could become ambiguous in future Rust grammar changes.

## Dependencies

This file is the central integrator for the local MBE modules: `macro_check`, `macro_parser`, `quoted`, `transcribe`, and `diagnostics`. It also depends on `rustc_ast`, `rustc_parse`, `rustc_session`, `rustc_feature`, `rustc_hir` macro attributes/kinds, lint definitions for Rust 2021 pattern compatibility and trailing semicolons, and `rustc_span` hygiene transparency.

## Integration points

`base::{TTMacroExpander, AttrProcMacro, BangProcMacro, MacResult}` use this file's expanders as the compiler-facing macro extension implementation. `expand::{parse_ast_fragment, ensure_complete_parse}` parses expansion output into the AST context requested by the caller. `proc_macro.rs` is a parallel expansion path for procedural macros, while this file handles declarative macros. `placeholders.rs` later fills AST placeholder nodes with the parsed expansion fragments.

## Risks

This file sits on many language boundaries: macro rule syntax, attribute and derive macro extensions, fragment parsing, hygiene transparency, edition-specific fragment behavior, and future-compatibility follow sets. Small changes can alter diagnostics, lint timing, or accepted macro grammar. `try_match_macro_attr` merges argument and body named matches, so duplicate metavariable names across those matchers are risky. The follow-set code relies on conservative approximations; relaxing it can create future grammar hazards, while tightening it can reject existing macros. Feature gates for `macro_attr`, `macro_derive`, and `macro_guard_matcher` must remain synchronized with parser behavior.

## Test/build signals

Coverage should include compiling `macro_rules!` definitions with function, attr, and derive rules; unmatched macro diagnostics; trace macro output; local rule usage and unused rule handling; follow-set violations for `expr`, `pat`, `ty`, `vis`, and `guard`; empty repetition rejection; trailing semicolon linting for expression macros; and feature-gated rule forms. A rustc build also checks trait implementations for `TTMacroExpander` and `AttrProcMacro` and catches signature drift with `base`.
