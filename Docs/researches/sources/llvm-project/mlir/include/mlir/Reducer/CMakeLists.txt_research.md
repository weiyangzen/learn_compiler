# Research: sources/llvm-project/mlir/include/mlir/Reducer/CMakeLists.txt

## Purpose
This CMake file wires the reducer public TableGen declarations into the MLIR build. It generates pass declarations, dialect reduction interface declarations, and reducer pass documentation.

## Important APIs/Data Structures
The file sets `LLVM_TARGET_DEFINITIONS` to `Passes.td` and invokes `mlir_tablegen(Passes.h.inc -gen-pass-decls -name Reducer)`. It registers `MLIRReducerIncGen`. It then targets `DialectReductionPatternInterface.td` and generates `DialectReductionPatternInterface.h.inc`, registering `MLIRDialectReductionPatternInterfaceIncGen`. `add_mlir_doc` emits reducer pass docs.

## Control Flow
During CMake configuration and build, TableGen consumes the `.td` files, produces generated `.inc` headers, and creates build targets that downstream libraries can depend on before including generated declarations.

## Dependencies
It depends on MLIR CMake macros such as `mlir_tablegen`, `add_mlir_generic_tablegen_target`, and `add_mlir_doc`, plus the local `Passes.td` and `DialectReductionPatternInterface.td` files.

## Integration Points
`Passes.h` includes the generated pass declarations and registration code. `ReductionPatternInterface.h` includes the generated dialect interface declarations.

## Risks
Target names and generated include names must match include sites exactly. Missing target dependencies can cause generated headers to be unavailable during parallel builds. Changing TableGen file names requires updating both CMake and includes.

## Test/Build Signals
A successful build should produce `Passes.h.inc` and `DialectReductionPatternInterface.h.inc`, build `MLIRReducerIncGen` and `MLIRDialectReductionPatternInterfaceIncGen`, and generate reducer pass documentation without missing include errors.
