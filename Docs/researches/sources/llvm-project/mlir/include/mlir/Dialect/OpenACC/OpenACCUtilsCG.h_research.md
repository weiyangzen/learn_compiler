# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCUtilsCG.h

## Purpose
`OpenACCUtilsCG.h` declares code-generation utilities for OpenACC lowering. It currently focuses on data-layout lookup and construction of `acc.compute_region` operations by cloning existing regions.

## Important APIs/Data Structures
- `getDataLayout(Operation *op, bool allowDefault)` returns an optional `DataLayout`, checking the operation or parent module and optionally falling back to a default layout.
- `buildComputeRegion(...)` creates an `acc.compute_region` with launch args, input args, origin string, optional outputs, kernel function/module names, optional stream, and an `IRMapping` used while cloning.

## Control Flow
`buildComputeRegion` clones the source region into a new isolated compute region. Launch operands become leading index block arguments, input captures become following block arguments, and multi-block source regions are wrapped in `scf.execute_region`. The mapping is both consumed and updated so callers can track original-to-cloned values.

## Dependencies
The header includes generated `OpenACC.h`, `IRMapping`, and `DataLayoutInterfaces.h`. The declaration references `ComputeRegionOp`, `RewriterBase`, `FlatSymbolRefAttr`, and MLIR `ValueRange`.

## Integration Points
Compute-construct decomposition, outlining, GPU lowering, and host/device specialization can call `buildComputeRegion` to standardize capture threading and region cloning. Type-interface implementations and data-clause lowering can use `getDataLayout` for byte-size and offset calculations.

## Risks
`inputArgsToMap` must match `inputArgs` in size when provided, or cloned uses can be wired to wrong values. Data-layout fallback may hide missing target-specific layout information if `allowDefault` is used where exact target layout matters. Multi-block wrapping changes region structure and must preserve terminator semantics.

## Test/Build Signals
Build checks implementation signature consistency. Tests should verify single-block and multi-block region cloning, correct ordering of launch and input block arguments, output value propagation, kernel symbol attributes, stream forwarding, and behavior with and without explicit data-layout specs.
