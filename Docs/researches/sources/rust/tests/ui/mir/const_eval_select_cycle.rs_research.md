# Research: sources/rust/tests/ui/mir/const_eval_select_cycle.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Source comments emphasize: Regression test for #122659

## Important APIs/Data Structures
- Functions: `f`, `g`.

## Control Flow
- Loops are used to keep values live, produce divergent bodies, or force repeated MIR/dataflow states.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- Imports include `std::intrinsics::const_eval_select`.
- Unstable features enabled: `core_intrinsics`, `const_eval_select`.

## Integration Points
- Integrates with rustc MIR construction, optimization, validation, and codegen-facing regression coverage.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.

## Test/Build Signals
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
- The compile flags are `-O --crate-type=lib`, which are part of the behavior under test.
