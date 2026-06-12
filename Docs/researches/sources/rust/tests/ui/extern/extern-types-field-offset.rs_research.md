# Research: sources/rust/tests/ui/extern/extern-types-field-offset.rs

## Purpose
This report covers only the listed source file. The file run-crash test for projecting through extern-type-containing fields where offset computation is impossible.

## Important APIs/Data Structures
Key source-level items detected:
- `type Opaque;`
- `struct Newtype(Opaque);`
- `struct S {`
- `fn main() {`
- `let x: &Newtype = unsafe { &*(&buf as *const _ as *const Newtype) };`
- `let x: &S = unsafe { &*(&buf as *const _ as *const S) };`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- ignore-backends: gcc
- feature gate(s): extern_types
- standard library paths via `std::`

## Integration Points
- Compiletest mode: run-crash, check-run-results.
- stderr normalization is part of the contract, so output wording is intentionally filtered for target-dependent text.

## Risks
- Runtime behavior matters, so optimizer, panic strategy, target ABI, and harness settings can affect the result.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- //@ run-crash
- //@ check-run-results
- //@ exec-env:RUST_BACKTRACE=0
- //@ normalize-stderr: "(core/src/panicking\.rs):[0-9]+:[0-9]+" -> "$1:$$LINE:$$COL"
- //@ normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""
- //@ ignore-backends: gcc
- #![feature(extern_types)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
