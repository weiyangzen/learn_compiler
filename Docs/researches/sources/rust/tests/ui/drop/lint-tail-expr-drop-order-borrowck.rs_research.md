# Research: sources/rust/tests/ui/drop/lint-tail-expr-drop-order-borrowck.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `lint-tail-expr-drop-order-borrowck.rs` (lint tail expr drop order borrowck). It carries expected diagnostics such as `NOTE: the lint level is defined here`, `ERROR: relative drop order changing`, `WARN: this changes meaning in Rust 2024`, plus 4 more.

## Important APIs/Data Structures
- Functions/methods: `should_lint_with_potential_borrowck_err`, `should_lint_with_unsafe_block`, `f`, `should_lint_with_big_block`, `another_temp_that_is_copy_in_arg`, `g`, `main`.
- Attributes/directives in code: `rustfmt::skip`, `#![deny]`.
- Expected diagnostics: `NOTE: the lint level is defined here`, `ERROR: relative drop order changing`, `WARN: this changes meaning in Rust 2024`, `NOTE: this temporary value will be dropped at the end of the block`, `NOTE: borrow later used by call`, `NOTE: for more information, see`, `NOTE: borrow later used here`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 7 diagnostic marker(s) identify where compilation must fail or warn.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `edition: 2021`.
- Expected diagnostics are part of the pass condition: 7 marker(s) are present.
- The source has 51 line(s), so review should focus on the local regression rather than broad project behavior.
