# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IR/CMakeLists.txt

## Purpose
Configures generation of the core Transform dialect, types, attributes, operations, enums, and documentation.

## Important APIs/Data Structures
The file generates `TransformDialect.h.inc` and `.cpp.inc` from `TransformDialect.td`, type declaration/definition inc files from `TransformTypes.td`, enum and attribute inc files from `TransformAttrs.td`, and operation files via `add_mlir_dialect(TransformOps transform)`. It also creates documentation for transform types and operations.

## Control Flow
CMake invokes TableGen in several phases: dialect, types, attributes/enums, then ops/docs. Generated targets are named `MLIRTransformDialectIncGen`, `MLIRTransformTypesIncGen`, `MLIRTransformDialectEnumIncGen`, and `MLIRTransformDialectAttributesIncGen`.

## Dependencies
Depends on local TableGen files for dialect, types, attributes, and ops, plus MLIR CMake macros.

## Integration Points
Generated include files are consumed by `TransformDialect.h`, `TransformAttrs.h`, `TransformOps.h`, and implementation files. The generated dialect/op/type/attr docs feed MLIR dialect documentation.

## Risks
Generation names are part of the include contract. If enum generation from `TransformAttrs.td` changes, headers including `TransformDialectEnums.h.inc` can fail. Adding new Transform IR constructs requires maintaining this generation file.

## Test/Build Signals
Signals include successful TableGen generation, successful compilation of Transform IR headers, and documentation generation. Missing `.inc` includes or absent op classes point to this file or its TableGen inputs.
