# Research: sources/rust/tests/ui/dropck/issue-24805-dropck-itemless.rs

## Purpose
This UI test targets drop check: outlives requirements, destructor ownership constraints, active borrows, and `Drop` impl well-formedness. The file-specific focus is `issue-24805-dropck-itemless.rs` (issue 24805 dropck itemless).

## Important APIs/Data Structures
- Types/traits/unions: `UserDefined`.
- Functions/methods: `drop`, `f_send`, `f_sized`, `f_sync`, `f_userdefined`, `main`.
- Macros: `impl_drop`, `body`.
- Impl blocks of interest: `UserDefined for i32`, `UserDefined for &'a T`, `Drop for $Id<T>`.
- Feature gates: `dropck_eyepatch`.
- Attributes/directives in code: `may_dangle`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- The file contains 1 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- requires feature gates `dropck_eyepatch`.

## Integration Points
- Integrates trait solving, outlives inference, destructor-check analysis, variance/associated-type reasoning, and borrow-check diagnostics.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- dropck tests are sensitive to solver changes and implied outlives reasoning.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 77 line(s), so review should focus on the local regression rather than broad project behavior.
