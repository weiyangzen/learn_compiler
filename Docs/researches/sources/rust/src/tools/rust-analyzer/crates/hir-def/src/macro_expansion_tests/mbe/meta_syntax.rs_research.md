# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/macro_expansion_tests/mbe/meta_syntax.rs

## Purpose
`mbe/meta_syntax.rs` tests parsing of macro definitions themselves rather than expansion semantics of ordinary macro bodies. It verifies accepted macro meta-syntax and rejected malformed macro definitions.

## Important APIs and Data Structures
The file uses `expect_test::expect` and the shared `check` helper. `well_formed_macro_rules` includes examples of valid matchers/transcribers: normal fragments, repetitions with various separators, reserved metavariable names, double-dollar syntax, literal `$`, and metavariable expressions like `${ignore($t)}` and `${index()}`.

`malformed_macro_rules` and `test_rustc_issue_57597` assert parse-error behavior for invalid rule structure, invalid fragment syntax, invalid double-dollar use, invalid metavariable expression calls, and problematic nested optional repetitions.

## Control Flow
The tests define macro rules, invoke them where needed, and compare the harness output. Well-formed definitions should remain in output without errors. Malformed definitions should emit `macro definition has parse errors` at the invocation sites, preserving the source text around them.

## Dependencies
The file depends on the macro-by-example definition parser in `hir_expand`, metavariable expression parser support, parser recovery, diagnostic formatting, and the macro expansion test harness.

## Integration Points
Correct macro definition parsing is prerequisite to macro resolution and expansion in `hir-def`. If invalid definitions are accepted or valid meta-syntax is rejected, downstream item-tree and name-resolution behavior will diverge from expected macro output.

## Risks
Macro meta-syntax evolves, especially around metavariable expressions and nested repetitions. Some syntax is intentionally odd but valid, such as `$` as a literal and reserved words as metavariable names. Over-tightening parser validation can reject valid macros; over-loosening can hide useful diagnostics.

## Test/Build Signals
This file is the direct signal for macro-definition parser regressions. Failures usually indicate changed parser acceptance, diagnostic emission, or expect output formatting.
