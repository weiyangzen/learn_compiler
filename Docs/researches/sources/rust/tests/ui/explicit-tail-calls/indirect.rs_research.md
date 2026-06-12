# Research: sources/rust/tests/ui/explicit-tail-calls/indirect.rs

## Purpose
`sources/rust/tests/ui/explicit-tail-calls/indirect.rs` is a rustc UI-test source focused on the explicit_tail_calls feature, become expressions, ABI constraints, CTFE, and borrow/type checking. The file is driven by compiletest directives and embedded source expectations; it has 87 lines and 2983 bytes. Harness outcome directives visible in the source: `run-pass`.

## Important APIs/Data Structures
- Test directives: `run-pass`, `ignore-backends: gcc`, `ignore-wasm`, `ignore-aix`, `ignore-csky`, `ignore-mips`, `ignore-mips64`, `ignore-powerpc`, `... 4 additional entries omitted from this compact per-file summary.`.
- Crate attributes: `#![feature(explicit_tail_calls)]`, `#![expect(incomplete_features)]`.
- Item attributes include `#[repr(C)]`, `#[derive(Default, Debug, Clone, Copy, PartialEq, Eq)]`, `#[inline(never)]`, `#[inline(never)]`, `#[inline(never)]`, `#[inline(never)]`, `#[inline(never)]`, `#[inline(never)]`.
- Declared Rust items: `struct Big`, `fn update_in_caller`, `fn helper`, `fn swapper`, `fn helper`, `fn swapper_derived`, `fn helper`, `fn main`.
- Item-kind counts: `fn`=7, `struct`=1.
- Macro calls visible in the test include `assert_eq!`.

## Control Flow
- `main` is the runtime entry point when the test is run; it either executes assertions/constructions or exists only to make the crate complete for a diagnostic scenario.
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
- Representation, discriminant, and variant-layout behavior is easy to regress because it spans type checking, const evaluation, layout calculation, and codegen.
- Feature gates and compile flags are test inputs; removing or renaming them changes the scenario rather than just the harness metadata.

## Test/Build Signals
- Compiletest directives found: `run-pass`, `ignore-backends: gcc`, `ignore-wasm`, `ignore-aix`, `ignore-csky`, `ignore-mips`, `ignore-mips64`, `ignore-powerpc`, `ignore-powerpc64`, `ignore-riscv64`, `... 2 additional entries omitted from this compact per-file summary.`.
- Embedded diagnostic annotations: `0`.
- Contains `fn main`, so a run-pass directive can execute source-level assertions when present.
- Contains source assertions, giving run-pass tests concrete runtime or const-evaluation checks.
