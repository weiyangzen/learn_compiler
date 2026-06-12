# Research: sources/rust/tests/ui/explicit-tail-calls/caller_is_track_caller.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/caller_is_track_caller.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 25 lines and 519 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(explicit_tail_calls)]`.
- Item attributes include `#[track_caller]`, `#[track_caller]`, `#[track_caller]`.
- Declared Rust items: `trait Trait`, `fn a`, `fn b`, `fn c`, `fn d`, `fn e`, `fn main`.
- Item-kind counts: `fn`=6, `trait`=1.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `become b(); //~ error: a function marked with \`#[track_caller]\` cannot perform a tail-call`; `become a(); //~ error: a function marked with \`#[track_caller]\` cannot perform a tail-call`; `become self.d(); //~ error: a function marked with \`#[track_caller]\` cannot perform a tail-call`.

## Dependencies
- Unstable features enabled or expected: `explicit_tail_calls`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- No `//@` directive is present in the source; compiletest defaults and inline diagnostics define the build expectation.
- Embedded diagnostic annotations: `3`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
