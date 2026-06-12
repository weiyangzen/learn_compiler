# Research: sources/llvm-project/mlir/lib/Conversion/ControlFlowToSCF/CMakeLists.txt

## Purpose
Defines the `MLIRControlFlowToSCF` conversion library for lifting CFG-style ControlFlow into Structured Control Flow.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ControlFlowToSCF.cpp` and generated conversion pass dependency.

## Control Flow
CMake registers the source, public conversion headers, and links the dialects and transform utilities required by CFG-to-SCF transformation.

## Dependencies
Links Analysis, Arith, ControlFlow, Func, SCF, UB, Pass, and TransformUtils libraries.

## Integration Points
Used by pipelines that want structured control-flow before further transformations or target lowering.

## Risks
The implementation relies on dominance analysis and utility transformation support; missing Analysis or TransformUtils linkage will break build or runtime pass behavior.

## Test/build signals
Build success and tests should check lifting of conditional branches, switches, loops, unreachable paths, and use of poison values for unreachable returns.
