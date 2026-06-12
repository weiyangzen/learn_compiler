# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Transforms/CMakeLists.txt

## Purpose
This CMake file drives TableGen generation for SparseTensor transform pass declarations, C API wrappers, and pass documentation.

## Important APIs and Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`. It generates `Passes.h.inc` with `-gen-pass-decls -name SparseTensor`, C API header and implementation fragments with prefix `SparseTensor`, declares the generated target `MLIRSparseTensorPassIncGen`, and emits pass documentation with `add_mlir_doc(Passes SparseTensorPasses ./ -gen-pass-doc)`.

## Control Flow
CMake invokes MLIR TableGen over the pass definition file, creates generated include fragments, registers a generated include dependency target, and configures documentation generation.

## Dependencies
The file depends on MLIR CMake TableGen macros and the sibling `Passes.td` source. Downstream C++ headers include the generated `Passes.h.inc`.

## Integration Points
`Transforms/Passes.h` uses `Passes.h.inc` for pass declarations and registration code. MLIR C API users rely on the generated C API fragments. Documentation builds use the generated SparseTensor pass documentation.

## Risks
Parallel builds require consumers to depend on `MLIRSparseTensorPassIncGen`. Changes to pass names, option names, or C API prefixes affect command-line interfaces and generated API stability.

## Test and Build Signals
Clean builds should generate all pass `.inc` files and docs. C API build tests and pass registration tests validate that generated declarations match the TableGen pass definitions.
