# Research: sources/llvm-project/mlir/examples/minimal-opt/CMakeLists.txt

## Purpose
Builds three minimal MLIR command-line tools that demonstrate progressively larger `mlir-opt` style dependencies.

## Important APIs/Data Structures
Targets `mlir-cat`, `mlir-minimal-opt`, and `mlir-minimal-opt-canonicalize`; helper calls `add_mlir_tool`, `llvm_update_compile_flags`, and `mlir_check_all_link_libraries`.

## Control Flow
It starts with parser/support/IR libraries for `mlir-cat`, appends opt/pass libraries for `mlir-minimal-opt`, then appends transforms for the canonicalize-enabled driver.

## Dependencies
Depends on MLIR libraries `MLIRParser`, `MLIRSupport`, `MLIRIR`, `MLIROptLib`, `MLIRPass`, `MLIRTransforms`, and LLVM `Support`.

## Integration Points
Integrated through `mlir/examples/CMakeLists.txt` and demonstrates how MLIR tools can be composed from small library sets.

## Risks
The mutable `LIBS` list is intentionally cumulative; accidental reordering or duplicate additions can obscure minimal dependency boundaries.

## Test/Build Signals
Signals are built executables and clean link-library checks for all three tools.
