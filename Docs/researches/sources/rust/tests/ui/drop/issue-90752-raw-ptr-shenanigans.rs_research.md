# Research: sources/rust/tests/ui/drop/issue-90752-raw-ptr-shenanigans.rs

## Purpose
This UI test validates destructor execution, drop order, panic behavior during drop, temporary lifetime changes, or compiler handling of `Drop` implementations. The file-specific focus is `issue-90752-raw-ptr-shenanigans.rs` (issue 90752 raw ptr shenanigans).

## Important APIs/Data Structures
- Types/traits/unions: `S`.
- Functions/methods: `drop`, `test`, `main`.
- Impl blocks of interest: `Drop for S<'a>`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!(*drops.borrow(), &[0])`.
- Pattern matching/conditional binding is part of the path under test, so binding modes and temporary scopes matter.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- imports `std::cell::RefCell`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates MIR drop elaboration, borrow checking, destructor scheduling, panic/unwind paths, and compiletest runtime/diagnostic validation.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- drop-order regressions are often subtle because MIR cleanup blocks, temporaries, and unwind paths interact.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 41 line(s), so review should focus on the local regression rather than broad project behavior.
