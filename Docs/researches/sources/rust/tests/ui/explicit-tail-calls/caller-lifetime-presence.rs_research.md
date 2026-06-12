# Research: sources/rust/tests/ui/explicit-tail-calls/caller-lifetime-presence.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/caller-lifetime-presence.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 51 lines and 1476 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Crate attributes: `#![feature(explicit_tail_calls)]`, `#![allow(incomplete_features)]`.
- Declared Rust items: `fn foo`, `fn bar`, `fn dummy`, `fn foo_`, `fn bar1`, `fn dummy2`, `fn foo__`, `fn bar2`, `fn dummy3`, `fn main`.
- Item-kind counts: `fn`=10.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `//~^ ERROR mismatched signatures`; `//~| NOTE \`become\` requires caller and callee to have matching signatures`; `//~| NOTE caller signature: \`fn(fn(&'a ()))\``; `//~| NOTE callee signature: \`fn(for<'a> fn(&'a ()))\``; `//~^ ERROR mismatched signatures`; `//~| NOTE \`become\` requires caller and callee to have matching signatures`; `//~| NOTE caller signature: \`fn(for<'a> fn(&'a ()))\``; `//~| NOTE callee signature: \`fn(fn(&'a ()))\``; `... 4 additional entries omitted from this compact per-file summary.`.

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
- Embedded diagnostic annotations: `12`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
