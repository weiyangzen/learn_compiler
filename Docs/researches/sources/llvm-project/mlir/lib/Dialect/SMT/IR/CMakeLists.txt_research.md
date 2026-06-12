# Research: sources/llvm-project/mlir/lib/Dialect/SMT/IR/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSMT` dialect library. It builds SMT attributes, dialect registration, operations, and types into a single MLIR component.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSMT ...)` declares the dialect library.
- Source files are `SMTAttributes.cpp`, `SMTDialect.cpp`, `SMTOps.cpp`, and `SMTTypes.cpp`.
- Generated dependencies include `MLIRSMTAttrIncGen`, `MLIRSMTEnumsIncGen`, and `MLIRSMTIncGen`.
- `add_dependencies(mlir-headers MLIRSMTIncGen)` ensures generated SMT op headers are available through the aggregate header target.

## Control Flow

CMake registers the implementation files, generated TableGen outputs, LLVM support component, and public MLIR link libraries. The target is then available for clients that need SMT dialect parsing, printing, verification, and operation classes.

## Dependencies

The target links `MLIRIR`, `MLIRInferTypeOpInterface`, `MLIRSideEffectInterfaces`, and `MLIRControlFlowInterfaces`, and uses LLVM `Support`. It depends on SMT TableGen outputs for attributes, enums, and ops.

## Integration Points

`MLIRSMT` is the central link target for users of the SMT dialect. It connects generated ODS declarations with the handwritten implementations in the same directory and participates in aggregate MLIR header generation.

## Risks

Missing generated dependencies can cause nondeterministic build failures when headers are used before TableGen emits them. Missing interface libraries can appear as link errors when SMT ops use inferred type, side-effect, or control-flow interfaces.

## Test/build signals

Successful build of `MLIRSMT` and `mlir-headers` is the main signal. Parser/printer and verifier tests for SMT operations, types, and attributes should link against this target without missing generated declarations.
