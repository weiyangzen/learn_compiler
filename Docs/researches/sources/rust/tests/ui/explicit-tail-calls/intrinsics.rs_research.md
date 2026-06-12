# Research: sources/rust/tests/ui/explicit-tail-calls/intrinsics.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/intrinsics.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 13 lines and 348 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(explicit_tail_calls, core_intrinsics)]`, `#![expect(incomplete_features, internal_features)]`.
- Declared Rust items: `fn trans`, `fn cats`, `fn main`.
- Item-kind counts: `fn`=3.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `unsafe { become std::mem::transmute(()) } //~ error: tail calling intrinsics is not allowed`; `become std::intrinsics::ctlz(x) //~ error: tail calling intrinsics is not allowed`.

## Dependencies
- Unstable features enabled or expected: `explicit_tail_calls`, `core_intrinsics`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Unsafe code, transmute, raw pointers, or unions make the test sensitive to validity/layout rules and target assumptions.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `2`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
