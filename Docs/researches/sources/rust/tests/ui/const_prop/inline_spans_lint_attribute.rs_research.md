# Research: sources/rust/tests/ui/const_prop/inline_spans_lint_attribute.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `inline spans lint attribute`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `fn add` is declared in `fn add(x: u8, y: u8) -> u8 {`.

## Control Flow
- contains `fn main` as the compiletest entry point.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `//@ compile-flags: -Zmir-opt-level=3`; `#![deny(warnings)]`; `#[allow(arithmetic_overflow)]`; `#[inline(always)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
