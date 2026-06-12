# Research: sources/rust/tests/ui/consts/const-negation.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const negation`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `const I` is declared in `const I: isize = -2147483648isize;`.
- `const I` is declared in `const I: isize = -9223372036854775808isize;`.
- `const J` is declared in `const J: usize = i32::MAX as usize;`.
- `const K` is declared in `const K: usize = -1i32 as u32 as usize;`.
- `const L` is declared in `const L: usize = i32::MIN as usize;`.
- `const M` is declared in `const M: usize = i64::MIN as usize;`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 6 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#![allow(overflowing_literals)]`; `#[cfg(target_pointer_width = "32")]`; `#[cfg(target_pointer_width = "64")]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
