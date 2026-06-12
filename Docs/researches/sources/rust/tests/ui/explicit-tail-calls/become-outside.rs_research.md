# Research: sources/rust/tests/ui/explicit-tail-calls/become-outside.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/become-outside.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 15 lines and 341 bytes. No explicit pass directive is present; compiletest infers behavior from the UI-test file and any inline expectations.

## Important APIs/Data Structures
- Test directives: `revisions: constant array`.
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(explicit_tail_calls)]`.
- Item attributes include `#[cfg(constant)]`, `#[cfg(array)]`.
- Declared Rust items: `struct Bad`, `fn f`, `fn main`, `const _`.
- Item-kind counts: `const`=1, `fn`=2, `struct`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Unstable features enabled or expected: `explicit_tail_calls`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `revisions: constant array`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
