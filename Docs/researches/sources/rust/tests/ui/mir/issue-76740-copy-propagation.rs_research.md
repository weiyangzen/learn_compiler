# Research: sources/rust/tests/ui/mir/issue-76740-copy-propagation.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for issue #76740. Copy propagation incorrectly assumed that Operand::Move does not mutate the local, and used the same v for each V::check call,

## Important APIs/Data Structures
- Functions: `new`, `check`, `main`.
- Structs: `V`.
- Impl blocks under test: `impl V`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- No external crate dependency is declared; the test depends only on the Rust language constructs in this file and compiletest itself.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.
- As a regression test, its narrow shape may encode a historical compiler bug rather than broad language coverage.

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- The compile flags are `-Zmir-opt-level=4`, which are part of the behavior under test.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
