# Research: sources/rust/tests/ui/explicit-tail-calls/support/bystack.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/support/bystack.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 110 lines and 3699 bytes. Harness outcome directives visible in the source: `build-pass`.

## Important APIs/Data Structures
- Test directives: `build-pass`, `ignore-backends: gcc`, `add-minicore`, `min-llvm-version: 22`, `revisions: i686`, `[i686] compile-flags: --target i686-unknown-linux-gnu`, `[i686] needs-llvm-components: x86`, `revisions: x86-64`, `... 49 additional entries omitted from this compact per-file summary.`.
- Crate attributes: `#![feature(no_core, explicit_tail_calls)]`, `#![expect(incomplete_features)]`, `#![no_core]`, `#![crate_type = "lib"]`.
- Item attributes include `#[repr(C)]`, `#[inline(never)]`, `#[unsafe(no_mangle)]`.
- Declared Rust items: `struct PassedByVal`, `fn callee`, `fn byval`.
- Item-kind counts: `fn`=2, `struct`=1.

## Control Flow
- There is no ordinary `main` entry point; control flow is exercised during parsing, name resolution, type checking, const evaluation, or auxiliary-crate compilation.
- The control-flow path uses `become` tail calls, making the exact callee signature, return type, ABI, and CTFE legality the tested behavior.
- No inline `//~` diagnostics are present, so success is checked by compilation or execution rather than matched error text.

## Dependencies
- Imports: `use minicore::*`.
- External crates: `extern crate minicore`.
- Unstable features enabled or expected: `no_core`, `explicit_tail_calls`.

## Integration Points
- Belongs to `tests/ui/explicit-tail-calls`, so it integrates with rustc compiletest as a focused regression or behavior check for the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking.
- `//@` directives are the primary contract with compiletest, controlling revisions, editions, flags, run mode, auxiliary crates, or environment settings.
- It touches parser/lowering support for `become`, function-call type checking, ABI validation, CTFE execution, and drop/borrow checking around tail-call boundaries.

## Risks
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Unsafe code, transmute, raw pointers, or unions make the test sensitive to validity/layout rules and target assumptions.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `build-pass`, `ignore-backends: gcc`, `add-minicore`, `min-llvm-version: 22`, `revisions: i686`, `[i686] compile-flags: --target i686-unknown-linux-gnu`, `[i686] needs-llvm-components: x86`, `revisions: x86-64`, `[x86-64] compile-flags: --target x86_64-unknown-linux-gnu`, `[x86-64] needs-llvm-components: x86`, `... 47 additional entries omitted from this compact per-file summary.`.
- Embedded diagnostic annotations: `0`.
