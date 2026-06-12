# Research: sources/rust/tests/ui/explicit-tail-calls/ret-ty-modulo-anonymization.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/ret-ty-modulo-anonymization.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 16 lines and 290 bytes. Harness outcome directives visible in the source: `check-pass`.

## Important APIs/Data Structures
- Test directives: `check-pass`.
- Crate attributes: `#![feature(explicit_tail_calls)]`, `#![expect(incomplete_features)]`.
- Declared Rust items: `fn foo`, `fn bar`, `fn main`.
- Item-kind counts: `fn`=3.
- Macro calls visible in the test include `todo!`.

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
- Compiletest directives found: `check-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
