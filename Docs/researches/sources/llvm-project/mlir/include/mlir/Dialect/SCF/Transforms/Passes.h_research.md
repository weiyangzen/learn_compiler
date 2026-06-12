# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Transforms/Passes.h

## Purpose
Public C++ declarations for SCF transform passes.

## Important APIs/Data Structures
Includes generated `Passes.h.inc` and declares constructors including loop specialization, canonicalization, parallel loop collapsing/fusion/specialization/tiling, range folding, forall conversions, parallel-to-nested-for conversion, and for-to-while conversion.

## Control Flow
No implementations are in the header. Clients create pass instances through these factories or use generated registration declarations from TableGen.

## Dependencies
Depends on `mlir/Pass/Pass.h` and generated SCF pass declarations.

## Integration Points
Included by pipeline construction code, tests, and pass implementation registration units.

## Risks
Manual constructor declarations must remain aligned with `Passes.td`. Option-bearing passes such as parallel loop tiling need constructor signatures consistent with implementation defaults.

## Test/Build Signals
C++ compilation validates factory declarations. Pipeline tests should instantiate and run each pass, checking both default behavior and option-driven behavior where exposed.
