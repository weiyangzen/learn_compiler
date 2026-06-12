# Research: sources/llvm-project/mlir/lib/Dialect/ArmSVE/IR/CMakeLists.txt

## Purpose

`ArmSVE/IR/CMakeLists.txt` defines the `MLIRArmSVEDialect` library target that builds the ArmSVE dialect implementation.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRArmSVEDialect ArmSVEDialect.cpp ...)` creates the dialect library target.
- `ADDITIONAL_HEADER_DIRS` points consumers at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/ArmSVE`.
- `DEPENDS MLIRArmSVEIncGen` ensures generated dialect/op/type headers exist before compilation.
- Public link libraries are `MLIRIR`, `MLIRLLVMDialect`, `MLIRVectorDialect`, and `MLIRSideEffectInterfaces`.

## Control Flow

CMake configures this target after the parent ArmSVE directory adds the `IR` subdirectory. The target compiles `ArmSVEDialect.cpp`, waits on ArmSVE TableGen generation, and exposes its MLIR/LLVM/vector dependencies transitively to users.

## Dependencies

The target depends on generated ArmSVE include files, MLIR core IR, LLVM dialect support, Vector dialect support, and side-effect interfaces referenced by generated operations.

## Integration Points

Transform, conversion, and transform-op libraries link against `MLIRArmSVEDialect` to create and match ArmSVE ops. MLIR tools that load ArmSVE IR need this library linked or registered through aggregate MLIR libraries.

## Risks

Missing generated dependencies can cause parallel build races. Omitting a public link dependency can break downstream consumers that include generated operation definitions requiring those dialect/interface symbols.

## Test/build signals

Build signals include a successful `MLIRArmSVEDialect` target and correct generation of `MLIRArmSVEIncGen`. Test signals are indirect: ArmSVE parser, verifier, and transform tests must link and load the dialect successfully.
