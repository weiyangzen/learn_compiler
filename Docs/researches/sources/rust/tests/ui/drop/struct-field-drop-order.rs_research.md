# Research: sources/rust/tests/ui/drop/struct-field-drop-order.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `struct-field-drop-order.rs` (struct field drop order).

## Important APIs/Data Structures
- Types/traits/unions: `Field`, `NoDropImpl`, `HasDropImpl`.
- Functions/methods: `new`, `drop`, `main`.
- Impl blocks of interest: `Field`, `Drop for Field`, `Drop for HasDropImpl`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(self.state.get(), self.number)`, `assert_eq!(self._one.state.get(), 0)`, `assert_eq!(state.get(), 4)`.

## Dependencies
- imports `std::rc::Rc`, `std::cell::Cell`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 69 line(s), so review should focus on the local regression rather than broad project behavior.
