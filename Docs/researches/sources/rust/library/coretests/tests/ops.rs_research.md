# Research: sources/rust/library/coretests/tests/ops.rs

## Purpose
This top-level ops test file validates range types, range syntax, range bounds, reference `Deref`/`DerefMut` impls, never-type `Not`, and formatting for ranges.

## Important APIs/Data Structures
It imports `Bound`, `Range`, `RangeFrom`, `RangeFull`, `RangeInclusive`, `RangeTo`, `RangeToInclusive`, `RangeBounds`, `OneSidedRange`, `OneSidedRangeBound`, `Deref`, and `DerefMut`. It declares submodules `control_flow` and `from_residual`.

## Control Flow
Tests iterate ranges, call `contains`, `is_empty`, `bound`, `cloned`, and `next`/`next_back`, compile-check range syntax in return statements, structurally match const range values, and validate debug formatting before and after inclusive-range exhaustion.

## Dependencies
It depends on `core::ops` and the standard formatting/test harness. The `test_range_is_empty` cases depend on floating-point NaN comparison behavior.

## Integration Points
This module groups generic operations tests and delegates `ControlFlow` and `FromResidual` coverage to sibling files under `ops/`.

## Risks
Range formatting and panic-free syntax checks are exact behavior contracts. Float range emptiness involving NaN and `-0.0` is a known edge. Structural matching of range constants depends on compiler pattern behavior.

## Test/Build Signals
Passing tests show range iterator behavior, bounds APIs, debug output, and reference deref traits remain compatible with the expected `core::ops` contract.
