# Research: sources/rust/tests/ui/mir/inliner-double-elaborate.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for https://github.com/rust-lang/rust/issues/50411: the MIR inliner was causing problems here because it would inline promoted code (which had already had elaborate-drops invoked on it) and then try to elaboate drops a

## Important APIs/Data Structures
- Functions: `main`.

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
- The compile flags are `-Zmir-opt-level=4`, which are part of the behavior under test.
