# Research: sources/rust/tests/ui/lint/rfc-2457-non-ascii-idents/lint-mixed-script-confusables-2.rs

## Purpose
Covers RFC 2457 identifier diagnostics for non-ASCII names, confusables, mixed scripts, and uncommon codepoints. The source is expected to type-check/compile without diagnostics at the checked level. The filename topic is `lint mixed script confusables 2`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `main`; statics `str`; lint attributes `deny(mixed_script_confusables)`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
`main` drives the test scenario by constructing the relevant expressions/items and triggering compile-time diagnostics or run-time assertions. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. It integrates with rustc lint registration, lint-level resolution, and diagnostic suggestion machinery.

## Risks
Macro expansion spans and hygiene are part of the test surface, so refactors can move diagnostics. Identifier spelling and Unicode codepoints are significant and should not be normalized by editors or formatters. Lint level interactions (`allow`, `warn`, `deny`, `forbid`, `expect`) are often the regression target.

## Test/Build Signals
directives: check-pass. no inline diagnostic annotations in this source.

## Source-Derived Notes
- Notable comments: this usage of Katakana confirms that Katakana is used intentionally..
- Lint/topic tokens seen in source: `non_ascii_idents`, `mixed_script_confusables`.
- Macro calls present: `println`, `meow`.
