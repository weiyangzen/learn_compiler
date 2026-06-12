# Research: sources/rust/tests/ui/explicit-tail-calls/ctfe-id-unlimited.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/ctfe-id-unlimited.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 34 lines and 1198 bytes. Harness outcome directives visible in the source: `[become_] run-pass`.

## Important APIs/Data Structures
- Test directives: `revisions: become_ return_`, `[become_] run-pass`.
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(explicit_tail_calls)]`.
- Item attributes include `#[cfg(become_)] _ => become inner(acc + 1, n - 1),`, `#[cfg(return_)] _ => return inner(acc + 1, n - 1),`.
- Declared Rust items: `fn rec_id`, `fn inner`, `fn main`, `const fn`, `const fn`, `const ORIGINAL`, `const ID_ED`, `const ASSERT`.
- Item-kind counts: `const`=5, `fn`=3.
- Macro calls visible in the test include `assert!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- Assertions are part of the observable behavior and turn layout, cast, macro, or expression results into run-pass checks.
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
- Compiletest directives found: `revisions: become_ return_`, `[become_] run-pass`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
