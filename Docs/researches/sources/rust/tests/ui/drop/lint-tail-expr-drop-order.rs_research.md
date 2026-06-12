# Research: sources/rust/tests/ui/drop/lint-tail-expr-drop-order.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `lint-tail-expr-drop-order.rs` (lint tail expr drop order). It carries expected diagnostics such as `NOTE: the lint level is defined here`, `NOTE: `#1` invokes this custom destructor`, `NOTE: `x` invokes this custom destructor`, plus 14 more.

## Important APIs/Data Structures
- Types/traits/unions: `LoudDropper`, `MyAdt`, `LoudDropper3`, `LoudDropper2`.
- Functions/methods: `drop`, `get`, `should_lint`, `should_not_lint_closure`, `should_lint_in_nested_items`, `should_lint_me`, `should_not_lint_params`, `should_not_lint`, `should_lint_in_nested_block`, `should_not_lint_in_match_arm`, `should_not_lint_when_consumed`, `should_not_lint_when_consumed_in_ctor`, `should_not_lint_when_moved`, `should_lint_into_async_body`, plus 8 more.
- Impl blocks of interest: `Drop for LoudDropper`, `LoudDropper`, `Drop for LoudDropper3`, `LoudDropper3`, `Drop for LoudDropper2`, `LoudDropper2`.
- Attributes/directives in code: `#![deny]`.
- Expected diagnostics: `NOTE: the lint level is defined here`, `NOTE: `#1` invokes this custom destructor`, `NOTE: `x` invokes this custom destructor`, `NOTE: `_x` invokes this custom destructor`, `NOTE: `x` calls a custom destructor`, `NOTE: `x` will be dropped later as of Edition 2024`, `ERROR: relative drop order changing in Rust 2024`, `NOTE: this value will be stored in a temporary; let us call it `#1``, plus 9 more.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 17 diagnostic marker(s) identify where compilation must fail or warn.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `edition: 2021`.
- Expected diagnostics are part of the pass condition: 17 marker(s) are present.
- The source has 250 line(s), so review should focus on the local regression rather than broad project behavior.
