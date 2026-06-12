# Research: sources/llvm-project/mlir/lib/Analysis/CMakeLists.txt

## Purpose
Defines the `MLIRAnalysis` library target, optional analysis sources, Presburger subdirectory inclusion, and public link dependencies.

## Important APIs/data structures
`LLVM_OPTIONAL_SOURCES` lists analysis implementation files that may be conditionally referenced. `add_mlir_library(MLIRAnalysis ...)` compiles core analysis sources including alias analysis, call graph, dataflow framework, data layout, liveness, CFG loop info, slices, topological sort utilities, dataflow analyses, and strided metadata range analysis.

## Control Flow
CMake first lists optional sources, adds the `Presburger` subdirectory, then creates the `MLIRAnalysis` target with header directories, generated header dependency `mlir-headers`, and public MLIR interface/dialect support libraries.

## Dependencies
Links public dependencies including call/control-flow/data-layout/function interfaces, dialect utils, integer range/divisibility/strided metadata inference interfaces, loop-like, side-effect, view-like interfaces, and `MLIRPresburger`.

## Integration Points
Any MLIR component needing common analyses links against `MLIRAnalysis`. Source additions under analysis directories must be mirrored in this CMake file to participate in builds.

## Risks
The optional source list and compiled source list are not identical; adding a file to only one can confuse build configurations. Public dependency growth affects downstream link surfaces.

## Test/build signals
Successful `MLIRAnalysis` build validates generated headers and all public link dependencies. Missing source entries usually surface as unresolved symbols or absent analysis implementations in downstream targets.
