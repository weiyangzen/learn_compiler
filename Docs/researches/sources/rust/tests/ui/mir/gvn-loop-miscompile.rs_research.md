# Research: sources/rust/tests/ui/mir/gvn-loop-miscompile.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `set_discriminant`, `main`, `get`.
- Enums: `Value`.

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

## Test/Build Signals
- `//@ run-pass` means the test must compile and execute successfully.
- The compile flags are `-O`, which are part of the behavior under test.
- Runtime assertions are part of the signal and should remain semantically tied to the compiler behavior under test.
