# Research: sources/rust/tests/ui/drop/tail-expr-drop-order.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `tail-expr-drop-order.rs` (tail expr drop order).

## Important APIs/Data Structures
- Types/traits/unions: `DropOrderCollector`, `LoudDrop`.
- Functions/methods: `drop`, `option_loud_drop`, `loud_drop`, `assert_sorted`, `edition_2021_around_2021`, `edition_2021_around_2024`, `edition_2024_around_2021`, `edition_2024_around_2024`, `main`.
- Impl blocks of interest: `Drop for LoudDrop<'_>`, `DropOrderCollector`.
- Attributes/directives in code: `macro_use`, `derive`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(result.len(), expected)`, `assert!(`.

## Dependencies
- imports `std::cell::RefCell`, `std::convert::TryInto`.
- declares extern crates `edition_2021_macros`, `edition_2024_macros`.
- compiletest auxiliary directives: `aux-build:edition-2021-macros.rs`, `aux-build:edition-2024-macros.rs`.
- compile flags from the source header: `compile-flags: -Z validate-mir`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build:edition-2021-macros.rs`, `aux-build:edition-2024-macros.rs`, `compile-flags: -Z validate-mir`, `edition: 2024`, `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 107 line(s), so review should focus on the local regression rather than broad project behavior.
