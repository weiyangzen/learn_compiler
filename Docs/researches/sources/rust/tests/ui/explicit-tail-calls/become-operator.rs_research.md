# Research: sources/rust/tests/ui/explicit-tail-calls/become-operator.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/become-operator.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 42 lines and 1130 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `run-rustfix`.
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(explicit_tail_calls)]`, `#![allow(unused)]`.
- Declared Rust items: `fn f`, `fn g`, `fn h`, `fn i_do_not_know_any_more_letters`, `fn builtin_index`, `fn a`, `fn b`, `fn main`.
- Item-kind counts: `fn`=8.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `become a + b; //~ error: \`become\` does not support operators`; `become a + b; //~ error: \`become\` does not support operators`; `become !x; //~ error: \`become\` does not support operators`; `become !x; //~ error: \`become\` does not support operators`; `become x[i] //~ error: \`become\` does not support operators`; `become *a ^= 1; //~ error: \`become\` does not support operators`; `become *b ^= 1; //~ error: \`become\` does not support operators`.

## Dependencies
- Imports: `use std::num::Wrapping`, `use std::ops::{Not, Add, BitXorAssign}`.
- Unstable features enabled or expected: `explicit_tail_calls`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `run-rustfix`.
- Embedded diagnostic annotations: `7`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
