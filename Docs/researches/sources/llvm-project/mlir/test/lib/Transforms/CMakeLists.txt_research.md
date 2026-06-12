# Research: sources/llvm-project/mlir/test/lib/Transforms/CMakeLists.txt

## Purpose
Builds the MLIR transform test support library and generated transform test ops.

## Important APIs/Data Structures
Uses `mlir_tablegen`, `add_public_tablegen_target`, conditional `add_mlir_pdll_library`, `add_mlir_library`, and target linking/include macros.

## Control Flow
Generates transform test op declarations/definitions, conditionally generates PDLL dialect-conversion patterns, then builds `MLIRTestTransforms` from listed C++ pass files and optional PDLL conversion source.

## Dependencies
Depends on TestDialect, MLIR analysis/func/infer-range/transforms/transform dialect libraries, and generated TableGen/PDLL outputs.

## Integration Points
Central build wiring for passes such as `test-inline`, `test-single-fold`, `test-control-flow-sink`, and transform dialect test extensions.

## Risks
Feature-gated PDLL source must match generated dependency; missing include directories break generated TestDialect references.

## Test/Build Signals
Build targets `MLIRTestTransformsOpsIncGen`, optional `MLIRTestDialectConversionPDLLPatternsIncGen`, and `MLIRTestTransforms` are the key signals.

Source length: 61 lines.
