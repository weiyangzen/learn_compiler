# Research: sources/rust/tests/ui/parser/as-precedence.rs

## Purpose

`sources/rust/tests/ui/parser/as-precedence.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a run-pass execution test, `as-precedence.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `run-pass`, `allow(`, `parser`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`.

Important attributes are `allow(unused_parens)`.

Semantic focus terms are `test`, `run-pass`, `allow(`, `parser`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Parser precedence test to help with [RFC 87 "Trait Bounds with Plus"][rfc-87], to check the`; `precedence of the `as` operator in relation to some arithmetic bin-ops and parentheses.`; `Editor's note: this test seems quite incomplete compared to what's possible nowadays. Maybe`; `there's another set of tests whose coverage overshadows this test?`; `[rfc-87]: https://rust-lang.github.io/rfcs/0087-trait-bounds-with-plus.html`; `run-pass`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans; runtime exit status and stderr/stdout behavior are validation signals.
