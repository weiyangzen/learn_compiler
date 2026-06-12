# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/CMakeLists.txt

## Purpose
Configures TableGen generation and documentation for SMT dialect IR.

## Important APIs/Data Structures
Uses `add_mlir_dialect(SMT smt)`, sets `LLVM_TARGET_DEFINITIONS` to `SMT.td`, emits attribute definitions with `-gen-attrdef-*`, emits enum declarations/definitions with `-gen-enum-*`, creates `MLIRSMTAttrIncGen` and `MLIRSMTEnumsIncGen`, and generates dialect docs.

## Control Flow
CMake registers dialect op/type generation first, then attribute and enum generated include targets, then documentation.

## Dependencies
Depends on `SMT.td` and the TableGen files it includes, including attributes and operation/type definitions.

## Integration Points
Supports public SMT headers such as `SMTAttributes.h` and generated op/type declarations used by SMT implementations.

## Risks
Attribute and enum generation are separate targets; missing dependencies can produce include-order build failures. Changing the root target definition affects all included SMT op families.

## Test/Build Signals
Successful generation of SMT dialect, attr, enum, and docs targets. C++ compilation of SMT IR implementation validates generated include availability.
