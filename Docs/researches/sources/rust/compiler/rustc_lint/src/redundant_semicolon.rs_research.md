# Research: sources/rust/compiler/rustc_lint/src/redundant_semicolon.rs

## Purpose

This file implements the `redundant_semicolons` early lint. It detects one or more empty statements in a block and suggests removing unnecessary trailing semicolons when the span is safe to edit.

## Important APIs and Data Structures

The lint is `REDUNDANT_SEMICOLONS`, implemented by `RedundantSemicolons`. It inspects AST `Block` and `StmtKind::Empty`. Consecutive semicolons are tracked as `Option<(Span, bool)>`, where the boolean records whether the sequence contains multiple semicolons. Diagnostics use `RedundantSemicolonsDiag` and optional `RedundantSemicolonsSuggestion`.

## Control Flow

`check_block` iterates statements. Empty statements start or extend a tracked sequence using `Span::to`; non-empty statements flush the current sequence through `maybe_lint_redundant_semis`. After the loop, it flushes again. `maybe_lint_redundant_semis` ignores dummy spans, suppresses suggestions for macro-expanded spans, and emits the lint with the sequence span and multiplicity.

## Dependencies

It depends on AST blocks/statements, spans, early lint context, and diagnostics from `lints.rs`.

## Integration Points

The lint runs early because empty semicolon statements are syntactic. It is independent from type checking and other lint passes.

## Risks

Span merging must accurately cover only redundant semicolons. Macro expansion handling avoids invalid fixes but still reports without suggestions. Dummy spans must be ignored to prevent unusable diagnostics.

## Test/Build Signals

Build validates AST API use. UI tests should cover single and multiple semicolons, semicolon sequences between statements, trailing sequences, macro-generated semicolons, and fix applicability.
