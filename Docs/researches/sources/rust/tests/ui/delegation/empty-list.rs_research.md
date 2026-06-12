# Research: sources/rust/tests/ui/delegation/empty-list.rs

## Purpose
This negative test ensures empty list delegation syntax is rejected.

## Important APIs/Data Structures
It defines empty module `m` and attempts `reuse m::{}`.

## Control Flow
Compilation parses and validates the empty list, then emits the expected error.

## Dependencies
It uses `fn_delegation` only.

## Integration Points
The test covers parser/lowering validation for list delegation.

## Risks
If empty lists become accepted as no-ops, this diagnostic expectation must be revised.

## Test/Build Signals
Expected signal is an error: empty list delegation is not supported.
