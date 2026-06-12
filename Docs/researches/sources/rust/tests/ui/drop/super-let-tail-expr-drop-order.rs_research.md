# Research: sources/rust/tests/ui/drop/super-let-tail-expr-drop-order.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `super-let-tail-expr-drop-order.rs` (super let tail expr drop order).

## Important APIs/Data Structures
- Types/traits/unions: `DropOrder`, `LogDrop`.
- Functions/methods: `f`, `main`, `log`, `drop`, `assert_drop_order`.
- Impl blocks of interest: `DropOrder`, `Drop for LogDrop<'o>`.
- Feature gates: `super_let`.
- Attributes/directives in code: `cfg`, `track_caller`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(order, expected)`.

## Dependencies
- imports `std::cell::RefCell`, `std::pin::pin`.
- requires feature gates `super_let`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Edition annotations make the result sensitive to edition-specific gates or lint defaults.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `revisions: e2021 e2024`, `[e2021] edition: 2021`, `[e2024] edition: 2024`.
- A successful compile and run is the main pass signal.
- The source has 192 line(s), so review should focus on the local regression rather than broad project behavior.
