# Research: sources/rust/library/coretests/tests/ops/control_flow.rs

## Purpose
This file tests selected `ControlFlow` behavior, including discriminant layout alignment with `Result` and convenience conversions to `Result`.

## Important APIs/Data Structures
It imports `core::intrinsics::discriminant_value` and `core::ops::ControlFlow`. The relevant variants are `Break` and `Continue`, compared against `Result::Err` and `Result::Ok`.

## Control Flow
`control_flow_discriminants_match_result` directly compares discriminant values for matching break/error and continue/ok cases. `control_flow_break_ok` and `control_flow_continue_ok` assert the conversion helpers return expected `Ok` or `Err`.

## Dependencies
It depends on an intrinsic and on `core::ops::ControlFlow`. The discriminant comparison is not stable public layout but is intentionally tested for performance-sensitive `?` lowering.

## Integration Points
The file is included by `ops.rs` and supports the broader try/control-flow ecosystem also touched by `result.rs` and `ops/from_residual.rs`.

## Risks
The discriminant-layout expectation is explicitly not stable surface area, so compiler or library layout changes could break this test even if public behavior remains correct. Helper method semantics are normal stable API checks.

## Test/Build Signals
Passing tests indicate `ControlFlow` discriminants still align with `Result` as intended and the `break_ok`/`continue_ok` helpers produce the expected results.
