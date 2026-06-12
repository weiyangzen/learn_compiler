# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Utils/XeGPUUtils.h

## Purpose

`XeGPUUtils.h` declares shared utility functions for XeGPU vector distribution, structural type conversion, chip detection, offset arithmetic, reductions, and layout attribute access.

## Important APIs and Data Structures

Important APIs include `flattenValues`, distributed vector type calculators, vector extract/insert helpers, SCF structural type conversion through tensor types, `getChipStr`, `addElementwise`, `addWithRightAligned`, subgroup/cross-lane reduction helpers, neutral-value creation, `getLargestDivisor`, distribute layout getters/setters, temporary layout attribute names/accessors, packed/transpose checks, and shape expansion matchers. Key types include `TensorDescType`, `DistributeLayoutAttr`, `LayoutAttr`, `VectorType`, `TypeConverter`, `OpFoldResult`, and `uArch`.

## Control Flow

Utilities are called by passes and patterns while rewriting XeGPU IR. Type helpers derive per-lane or distributed vector shapes from descriptor layouts. Reduction helpers emit vector reductions and shuffle patterns. Layout accessors read descriptor layouts, operand/result attributes, or temporary attributes used before final type conversion.

## Dependencies

It depends on XeGPU IR definitions, MLIR builtin types and operation definitions, vector combining kinds, pattern rewriting, and target uArch metadata.

## Integration Points

This header supports layout propagation, subgroup/workitem distribution, vector linearization, SCF conversion, and XeGPU lowering. It is also used by layout implementation utilities to keep layout attribute handling consistent.

## Risks

Distributed vector shape calculations must match layout semantics and hardware lane counts. Temporary attribute APIs are marked transitional and can leak into final IR if cleanup is incomplete. Reduction lowering currently notes limited support for 2D-to-1D cases.

## Test/Build Signals

Signals include unit or pass tests for distributed shape derivation, SCF type conversion, chip attribute lookup, offset alignment arithmetic, subgroup reduction correctness, temporary layout attribute round trips, and packed/transpose decisions against uArch data.
