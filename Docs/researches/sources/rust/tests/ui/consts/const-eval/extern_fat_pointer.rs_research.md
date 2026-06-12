# Research: sources/rust/tests/ui/consts/const-eval/extern_fat_pointer.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `extern fat pointer`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking. It enables unstable feature gate(s): `extern_types`.

## Important APIs/Data Structures
- `type Opaque` is declared in `type Opaque;`.
- `const FOO` is declared in `const FOO: *const u8 = &42 as *const _ as *const Opaque as *const u8;`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).

## Dependencies
- contains an `extern` block for foreign item linkage.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.
- Depends on unstable feature gates whose acceptance rules and diagnostics can shift.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![feature(extern_types)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
