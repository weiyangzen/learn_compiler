# Research: sources/rust/tests/ui/mir/lint/assignment-overlap.rs

## Purpose
- This test feeds custom MIR to the MIR lint pipeline and expects validation to detect a malformed operation.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`.
- Uses `#[custom_mir]` and/or `mir!` to provide MIR directly to the compiler pipeline.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.
- The test reaches MIR building, optimization, or validation through a compact Rust program whose observable signal is compile success, expected diagnostics, or runtime behavior.

## Dependencies
- External crates referenced in source: `core`.
- Imports include `core::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.
- Standard/core library touchpoints include `core::intrinsics`.

## Integration Points
- Integrates with the MIR lint/validation path enabled by `-Zlint-mir` and compiletest failure-status checking.

## Risks
- MIR optimization regressions can be silent unless the compiletest mode, panic pattern, or inline annotations continue to exercise the intended pass.
- The source intentionally uses unsafe or synthetic constructs; it should not be generalized as ordinary safe-code guidance.

## Test/Build Signals
- Failure-mode directives require the listed diagnostics or failure status rather than a successful build.
- The compile flags are `--crate-type=lib -Zlint-mir -Ztreat-err-as-bug`, which are part of the behavior under test.
- Inline annotations expect diagnostics including `ERROR broken MIR`, `ERROR encountered `_1 = copy _1` statement with overlapping memory`.
