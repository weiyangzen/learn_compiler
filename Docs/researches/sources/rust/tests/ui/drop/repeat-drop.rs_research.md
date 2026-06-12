# Research: sources/rust/tests/ui/drop/repeat-drop.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `repeat-drop.rs` (repeat drop).

## Important APIs/Data Structures
- Types/traits/unions: `DropChecker`, `DropPanic`.
- Functions/methods: `drop`, `value_zero`, `value_one`, `const_zero`, `const_one`, `const_generic_zero`, `const_generic_one`, `allow_promote`, `on_unwind`, `main`.
- Macros: `check_drops`.
- Constants/statics: `static CHECK`, `const DROP_CHECKER`.
- Impl blocks of interest: `Drop for DropChecker`, `Drop for DropPanic`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `panic!("Found {}, should have found {}", CHECK, self.0 - 1)`, `assert_eq!(CHECK, $l) }`, `panic!()`.
- The file contains 10 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`, `needs-unwind`.
- A successful compile and run is the main pass signal.
- The source has 123 line(s), so review should focus on the local regression rather than broad project behavior.
