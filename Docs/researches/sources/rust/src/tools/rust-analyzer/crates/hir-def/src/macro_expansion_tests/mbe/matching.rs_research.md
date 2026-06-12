# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe/matching.rs

## Purpose
`mbe/matching.rs` focuses on declarative macro matcher behavior. It tests how fragment specifiers match literals, expressions, statements, patterns, visibility fragments, raw identifiers, and edition-sensitive grammar forms.

## Important APIs and Data Structures
The file uses `expect_test::expect` and the shared `check` helper. Tests are small fixtures that define a `macro_rules!` macro, invoke it, and assert expanded output or macro errors.

Covered cases include unary-minus literals, bad literals, empty comment expression matching, automatic semicolon insertion behavior for `$stmt`, statement boundaries, range patterns, trailing visibility fragments, let-expression rejection for `$expr`, edition-2024 inline const expression acceptance, raw metavariable names, and meta fragments followed by fat arrows.

## Control Flow
Each test exercises matcher selection before transcription. For example, `unary_minus_is_a_literal` checks rule precedence between `$literal` and `$tt`; `expr_inline_const` runs the same fixture under 2021 and 2024 editions to assert grammar differences; `stmt_boundaries` stringifies matched statements to expose how the matcher splits input.

## Dependencies
The file depends on the macro-by-example matcher, syntax parser, edition handling, and the macro expansion test harness. It indirectly relies on `hir_expand` fragment parsing and rust-analyzer's diagnostic formatting for matcher failures.

## Integration Points
Matcher behavior determines which macro rule expansion reaches `hir-def` item, statement, or expression lowering. Correct matching is essential before item-tree construction and name resolution see expanded code.

## Risks
Fragment grammar changes by Rust edition and parser recovery policy. Small changes can alter rule selection, leftover-token errors, or expansion text. Statement matching has known mismatches with rustc in at least one FIXME, so compatibility expectations need care.

## Test/Build Signals
This file is the direct signal for matcher regressions. Failures usually point to fragment parser changes, edition gating changes, or diagnostic text/range changes.
