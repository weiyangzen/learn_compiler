# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/parser.rs

## Purpose
This file parses macro-by-example token-tree syntax into a `MetaTemplate` AST. It recognizes metavariables (`$x:expr`), repetitions (`$(...)*`), special `$crate` handling, and RHS-only metavariable expressions such as `${ignore}`, `${index}`, `${count}`, `${len}`, and `${concat}`.

## Important APIs and data structures
- `parse_rule_style` recognizes optional `unsafe`, `attr(...)`, and `derive(...)` rule prefixes.
- `MetaTemplate` wraps a boxed list of `Op`s and exposes `parse_pattern`, `parse_template`, and `iter`.
- `Op` models variables, ignored variables, index/length/count/concat expressions, repetitions, subtrees, literals, glued punctuations, and identifiers.
- `MetaVarKind` maps fragment specifiers to matcher behavior.
- `RepeatKind`, `ExprKind`, `Separator`, and `ConcatMetaVarExprElem` describe repetition and metavariable-expression details.

## Control flow
`MetaTemplate::parse` loops through a `TtIter`, calling `next_op` for each token-tree element. `next_op` treats `$` specially: `$ident` becomes a variable, `$crate` becomes a special identifier, `$()` becomes a repetition after `parse_repeat`, and `${}` becomes a template-only metavariable expression. Pattern mode requires fragment specifiers via `eat_fragment_kind`; template mode leaves variables untyped. Separators are accumulated until `*`, `+`, or `?` identifies the repeat kind.

## Dependencies
The file depends on `tt` token-tree iterators, `arrayvec` for glued punct/separator storage, `intern` symbols, `span` editions and syntax contexts, and public error/style types from `mbe`.

## Integration points
`lib.rs` uses this parser to parse macro rule LHS and RHS. `matcher.rs` consumes `Op::Var`, `Op::Repeat`, `Separator`, and `MetaVarKind`. `transcriber.rs` consumes template-side operations and metavariable expressions.

## Risks
Edition-dependent fragment parsing (`pat` and `expr`) must match Rust semantics. Separator parsing is intentionally restrictive and can reject unusual punctuation or malformed lifetime separators. RHS metavariable expressions are rejected on matchers, so mode handling is safety-critical. Boolean literals are allowed as variable names, which is a special macro syntax compatibility case.

## Test/build signals
Macro expansion tests cover expression editions, repetitions, `$crate`, negative literals, and token-tree passthrough. Adding fragment kinds or metavariable expressions should be accompanied by tests in `mbe/src/tests.rs` and higher-level macro expansion fixtures.
