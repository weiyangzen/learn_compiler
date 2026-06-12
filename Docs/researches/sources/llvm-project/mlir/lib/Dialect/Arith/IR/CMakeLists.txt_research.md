# Research: sources/llvm-project/mlir/lib/Dialect/Arith/IR/CMakeLists.txt

## Purpose

This CMake file defines the Arith dialect IR build targets. It declares optional source files, generates canonicalization rewriter code from TableGen, builds the main `MLIRArithDialect` library, and builds a separate `MLIRArithValueBoundsOpInterfaceImpl` library for external value-bounds interface models.

## Important APIs/data structures

Important CMake APIs are `set(LLVM_OPTIONAL_SOURCES ...)`, `set(LLVM_TARGET_DEFINITIONS ...)`, `mlir_tablegen`, `add_public_tablegen_target`, and `add_mlir_dialect_library`.

The main source list for `MLIRArithDialect` includes `ArithOps.cpp`, `ArithDialect.cpp`, `InferIntDivisibilityOpInterfaceImpl.cpp`, and `InferIntRangeInterfaceImpls.cpp`. `ValueBoundsOpInterfaceImpl.cpp` is listed as optional but compiled into its own `MLIRArithValueBoundsOpInterfaceImpl` library.

## Control Flow

CMake first declares the optional source set. It then sets `ArithCanonicalization.td` as the active TableGen definition file and generates `ArithCanonicalization.inc` with `-gen-rewriters`. The generated file is exposed through `MLIRArithCanonicalizationIncGen`.

Next, it creates `MLIRArithDialect`, adds the Arith include directory, declares dependencies on generated Arith operation/interface targets, and links the dialect with cast, dialect, integer divisibility/range, infer type, IR, and UB libraries. Finally, it creates `MLIRArithValueBoundsOpInterfaceImpl` as a separate library that links back to `MLIRArithDialect`, `MLIRIR`, and `MLIRValueBoundsOpInterface`.

## Dependencies

The build depends on Arith generated op/interface targets (`MLIRArithOpsIncGen`, `MLIRArithOpsInterfacesIncGen`), canonicalization TableGen generation, and public MLIR libraries such as `MLIRCastInterfaces`, `MLIRDialect`, `MLIRInferIntDivisibilityOpInterface`, `MLIRInferIntRangeCommon`, `MLIRInferIntRangeInterface`, `MLIRInferTypeOpInterface`, `MLIRIR`, `MLIRUBDialect`, and `MLIRValueBoundsOpInterface`.

## Integration Points

This file integrates Arith IR with the broader MLIR build. The split between `MLIRArithDialect` and `MLIRArithValueBoundsOpInterfaceImpl` lets clients choose whether to link external value-bounds implementations. The generated canonicalization target must be available before compiling `ArithOps.cpp`, which includes `ArithCanonicalization.inc`.

## Risks

Target membership matters. If a source implementing promised interfaces is omitted from the right library, runtime interface availability can differ from dialect declarations. If `ArithCanonicalization.td` changes but the TableGen target is not wired correctly, `ArithOps.cpp` will fail to include generated pattern classes. Public link dependencies must stay aligned with headers used by the sources; missing dependencies can appear only in certain shared/static build configurations.

## Test/build signals

The direct signal is successful CMake generation and building of `MLIRArithCanonicalizationIncGen`, `MLIRArithDialect`, and `MLIRArithValueBoundsOpInterfaceImpl`. Downstream signals include being able to link tools that use Arith folding/range/divisibility interfaces without undefined symbols, and being able to opt into value-bounds external models by linking the separate interface implementation library.
