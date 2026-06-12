# Research: sources/rust/tests/ui/drop/or-pattern-drop-order.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `or-pattern-drop-order.rs` (or pattern drop order). It carries expected diagnostics such as `WARN value assigned to `z` is never read`, `WARN value assigned to `y` is never read`, `WARN value assigned to `x` is never read`.

## Important APIs/Data Structures
- Types/traits/unions: `DropOrder`, `LogDrop`.
- Functions/methods: `drop`, `assert_drop_order`, `main`.
- Impl blocks of interest: `Drop for LogDrop<'o>`.
- Attributes/directives in code: `track_caller`, `expect`.
- Expected diagnostics: `WARN value assigned to `z` is never read`, `WARN value assigned to `y` is never read`, `WARN value assigned to `x` is never read`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 3 diagnostic marker(s) identify where compilation must fail or warn.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(order, correct_order)`.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.

## Dependencies
- imports `std::cell::RefCell`, `std::ops::Drop`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- Expected diagnostics are part of the pass condition: 3 marker(s) are present.
- The source has 130 line(s), so review should focus on the local regression rather than broad project behavior.
