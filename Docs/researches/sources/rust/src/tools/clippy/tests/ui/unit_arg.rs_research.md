# Research: sources/rust/src/tools/clippy/tests/ui/unit_arg.rs

## Purpose
Clippy UI regression fixture for `unit_arg` with supporting coverage for `let_unit_value`, `needless_question_mark`, `never_loop`, focused on unfixable or intentionally non-rustfixable cases. The file is 174 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unit_arg`, `let_unit_value`, `needless_question_mark`, `never_loop`, `no_effect`, `or_fun_call`, `self_named_constructors`, `uninlined_format_args`, `unnecessary_wraps`, `unused_unit`, and 2 more.
- Crate attributes/directives include: `warn(clippy::unit_arg)`, `allow(unused_must_use, unused_variables)`, `@aux-build: proc_macros.rs`, `@no-rustfix: overlapping suggestions`.
- Functions: `foo`, `foo3`, `bar`, `baz`, `do_it`, `bad`, `ok`, `question_mark`, `unit_fn`, `fallible`, `returning_expr`, `taking_multiple_units`, and 4 more.
- Types and traits: `Bar`, `A`, `B`, `Tr`.
- Modules/macros: `issue_2945`, `mac`.
- Method-call surface under test includes: `bar`, `or`.
- Macro-call surface includes: `println`, `vec`, `with_span`, `macro_rules`, `mac`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `foo`, `foo3`, `bar`, `baz`, `do_it`, and 10 more isolate individual cases; modules `issue_2945` group issue regressions or special environments; macros `mac` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `proc_macros`
- `proc_macros::with_span`
- `std::fmt::Debug`
- `proc_macros.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Rustfix output is intentionally disabled; accidental suggestion-applicability changes may not be caught by `.fixed` output.
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Compiletest directives: `@aux-build: proc_macros.rs`; `@no-rustfix: overlapping suggestions`.
- Expected diagnostics are encoded with 13 `//~` annotations.
- The file opts out of rustfix reference generation.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
