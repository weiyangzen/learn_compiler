# Research: sources/rust/tests/ui/parser/assoc/assoc-oddities-3.rs

## Purpose

`sources/rust/tests/ui/parser/assoc/assoc-oddities-3.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a run-pass execution test, `assoc-oddities-3.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `run-pass`, `Pin`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `that_odd_parse`, `check_issue_28777`, and `main`.

Semantic focus terms are `test`, `run-pass`, `Pin`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Check that braces has the expected precedence in relation to index op and some arithmetic`; `bin-ops involving nested braces.`; `This is a regression test for [Wrapping expr in curly braces changes the operator precedence`; `#28777](https://github.com/rust-lang/rust/issues/28777), which was fixed by`; `<https://github.com/rust-lang/rust/pull/30375>.`; `run-pass`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans; runtime exit status and stderr/stdout behavior are validation signals.
