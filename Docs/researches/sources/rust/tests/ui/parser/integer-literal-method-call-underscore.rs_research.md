# Research: sources/rust/tests/ui/parser/integer-literal-method-call-underscore.rs

## Purpose

`sources/rust/tests/ui/parser/integer-literal-method-call-underscore.rs` is a Rust parser UI test for syntax acceptance, recovery, and diagnostics. As a run-pass execution test, `integer-literal-method-call-underscore.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `start`, `run-pass`, and `parser recovery`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `_method_on_numbers`, and `main`; traits: `Tr`.

Semantic focus terms are `start`, `run-pass`, and `parser recovery`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on the parser, lexer, macro parser, and diagnostic recovery machinery.

## Integration Points

It integrates with parser recovery, lexer tokenization, macro fragment handling, and `.stderr`/diagnostic normalization in compiletest. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are parser recovery changes can move errors between tokens or suppress later diagnostics.

## Test/Build Signals

Compiletest directives include `Checks that methods with names starting with an underscore (`_`) can be`; `successfully called directly on integer literals, confirming the correct`; `parsing of such expressions where the underscore is part of the method identifier.`; `run-pass`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; the relevant `.stderr` normalization should remain stable for parser wording and spans; runtime exit status and stderr/stdout behavior are validation signals.
