# Research: sources/rust/tests/ui/drop/repeat-drop-2.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `repeat-drop-2.rs` (repeat drop 2). It carries expected diagnostics such as `ERROR use of moved value: `foo` [E0382]`, `ERROR destructor of `String` cannot be evaluated at compile-time [E0493]`, `ERROR E0381`.

## Important APIs/Data Structures
- Functions/methods: `borrowck_catch`, `must_be_init`, `main`.
- Constants/statics: `const _`.
- Expected diagnostics: `ERROR use of moved value: `foo` [E0382]`, `ERROR destructor of `String` cannot be evaluated at compile-time [E0493]`, `ERROR E0381`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 3 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 3 marker(s) are present.
- The source has 15 line(s), so review should focus on the local regression rather than broad project behavior.
