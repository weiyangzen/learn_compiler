# Research: sources/rust/tests/ui/delegation/empty-glob.rs

## Purpose
This negative test ensures glob delegation from a trait with no reusable items is rejected.

## Important APIs/Data Structures
It defines empty `Trait`, `S`, and an inherent impl with `reuse Trait::*`.

## Control Flow
Compilation resolves the empty glob and emits an unsupported empty glob delegation error.

## Dependencies
It uses `fn_delegation` only.

## Integration Points
The test covers delegation expansion validation for glob selectors.

## Risks
If empty glob delegation becomes a no-op, this test's expected behavior would need to change.

## Test/Build Signals
Expected signal is an error: empty glob delegation is not supported.
