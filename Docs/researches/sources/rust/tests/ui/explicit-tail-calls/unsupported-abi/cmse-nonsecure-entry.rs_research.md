# Research: sources/rust/tests/ui/explicit-tail-calls/unsupported-abi/cmse-nonsecure-entry.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/unsupported-abi/cmse-nonsecure-entry.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 22 lines and 708 bytes. The expected behavior is primarily a diagnostic test, using inline `//~` annotations rather than a run-pass assertion.

## Important APIs/Data Structures
- Test directives: `add-minicore`, `ignore-backends: gcc`, `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`, `needs-llvm-components: arm`.
- Crate attributes: `#![expect(incomplete_features)]`, `#![feature(no_core, explicit_tail_calls, cmse_nonsecure_entry)]`, `#![no_core]`.
- Item attributes include `#[inline(never)]`, `#[unsafe(no_mangle)]`.
- Declared Rust items: `fn entry`, `fn become_nonsecure_entry`.
- Item-kind counts: `fn`=2.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- Branching is explicit through `match` or `if`, so the test can verify variant selection, expression typing, or diagnostic span placement across arms/branches.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- Inline diagnostics expected by compiletest: `//~^ ERROR ABI does not support guaranteed tail calls`.

## Dependencies
- Imports: `use minicore::*`.
- External crates: `extern crate minicore`.
- Compiler flags from the source: `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`.
- Unstable features enabled or expected: `no_core`, `explicit_tail_calls`, `cmse_nonsecure_entry`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- Inline `//~` annotations bind compiler diagnostics to exact source spans and message fragments, making this file sensitive to diagnostic wording and recovery changes.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Diagnostic wording, labels, or recovery spans are part of the contract; compiler refactors can require deliberate expectation updates.
- Unsafe code, transmute, raw pointers, or unions make the test sensitive to validity/layout rules and target assumptions.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `add-minicore`, `ignore-backends: gcc`, `compile-flags: --target thumbv8m.main-none-eabi --crate-type lib`, `needs-llvm-components: arm`.
- Embedded diagnostic annotations: `1`.
