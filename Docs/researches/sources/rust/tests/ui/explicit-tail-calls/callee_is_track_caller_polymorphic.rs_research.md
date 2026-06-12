# Research: sources/rust/tests/ui/explicit-tail-calls/callee_is_track_caller_polymorphic.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/callee_is_track_caller_polymorphic.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 21 lines and 405 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`, `no-pass-override (checks for a warning produced by codegen)`, `ignore-backends: gcc`.
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(explicit_tail_calls)]`.
- Item attributes include `#[track_caller]`.
- Declared Rust items: `trait Trait`, `impl Trait for ()`, `fn c`, `fn f`, `fn main`.
- Item-kind counts: `fn`=3, `impl`=1, `trait`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `//~^ warning: tail calling a function marked with \`#[track_caller]\` has no special effect`.

## Dependencies
- Unstable features enabled or expected: `explicit_tail_calls`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `run-pass`, `no-pass-override (checks for a warning produced by codegen)`, `ignore-backends: gcc`.
- Embedded diagnostic annotations: `1`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
