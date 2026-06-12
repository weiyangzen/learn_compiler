# Research: sources/rust/tests/ui/drop/missing-drop-method.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `missing-drop-method.rs` (missing drop method). It carries expected diagnostics such as `ERROR not all trait items implemented, missing: `drop``.

## Important APIs/Data Structures
- Types/traits/unions: `DropNoMethod`.
- Functions/methods: `main`.
- Impl blocks of interest: `Drop for DropNoMethod`.
- Expected diagnostics: `ERROR not all trait items implemented, missing: `drop``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 4 line(s), so review should focus on the local regression rather than broad project behavior.
