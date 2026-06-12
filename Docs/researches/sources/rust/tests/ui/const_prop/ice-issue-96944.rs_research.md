# Research: sources/rust/tests/ui/const_prop/ice-issue-96944.rs

## Purpose
This Rust UI test covers MIR constant propagation behavior for `ice issue 96944`. It is scoped to `sources/rust/tests/ui/const_prop` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen.

## Important APIs/Data Structures
- `trait BitSplit` is declared in `pub trait BitSplit {`.
- `type Half` is declared in `type Half;`.
- `fn merge` is declared in `fn merge(halves: [Self::Half; 2]) -> Self;`.
- `impl` block exercises trait/type behavior through `impl BitSplit for $int {`.
- `type Half` is declared in `type Half = $half;`.
- `fn merge` is declared in `fn merge(halves: [Self::Half; 2]) -> Self {`.
- `const HALF_SIZE` is declared in `const HALF_SIZE: usize = std::mem::size_of::<$half>() * 8;`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 1 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `impl_ints!`.
- uses macro invocation `macro_rules!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.
- MIR const-prop optimizations must not turn a regression test into an ICE or miscompile.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`; `#![crate_type = "lib"]`; `#![allow(arithmetic_overflow)]`; `#[inline]`.
