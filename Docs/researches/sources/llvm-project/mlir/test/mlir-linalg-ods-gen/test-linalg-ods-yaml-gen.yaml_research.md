# Research: sources/llvm-project/mlir/test/mlir-linalg-ods-gen/test-linalg-ods-yaml-gen.yaml

## Purpose
Tests `mlir-linalg-ods-yaml-gen` by feeding structured Linalg op YAML and checking generated ODS declarations and C++ implementation.

## Important APIs/Data Structures
Uses YAML tags such as `LinalgOpConfig`, `LinalgOpMetadata`, `LinalgStructuredOpConfig`, operand definitions, indexing maps, iterator types, and scalar expression trees.

## Control Flow
The generator reads multiple YAML documents, emits ODS or implementation output depending on command-line options, and FileCheck verifies builders, attributes, indexing maps, region builders, interfaces, and canonicalizer hooks.

## Dependencies
Depends on Linalg ODS YAML schema, affine map syntax, FileCheck, and the `mlir-linalg-ods-yaml-gen` tool substitution.

## Integration Points
Lives under the MLIR lit suite and validates schema-to-ODS integration for structured Linalg op generation.

## Risks
YAML schema, enum names, or generated code formatting changes can break checks even when behavior remains equivalent.

## Test/Build Signals
Two RUN lines validate both `--o-ods-decl=-` and `--o-impl=-` outputs.

RUN lines observed: `mlir-linalg-ods-yaml-gen %s --o-ods-decl=- | FileCheck %s --check-prefix=ODS` | `mlir-linalg-ods-yaml-gen %s --o-impl=- | FileCheck %s --check-prefix=IMPL`

Source length: 386 lines.
