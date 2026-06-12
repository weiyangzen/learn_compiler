# Research: sources/rust/tests/ui/mir/inline-causes-trimmed-paths.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.

## Important APIs/Data Structures
- Functions: `coerce`, `coerce_again`, `main`.
- Structs: `Array`, `Slice`, `Wrap`.
- Traits: `Storage`.
- Type aliases: `Buffer`.
- Impl blocks under test: `impl Storage for Array<N>`, `impl Storage for Slice`.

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
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
- The compile flags are `-Zinline-mir`, which are part of the behavior under test.
