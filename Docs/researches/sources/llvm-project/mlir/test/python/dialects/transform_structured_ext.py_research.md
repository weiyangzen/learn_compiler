# Research: sources/llvm-project/mlir/test/python/dialects/transform_structured_ext.py

## Purpose

`transform_structured_ext.py` is the broad Python binding test for structured transform extension operations used by Linalg and structured-code transformations.

## Important APIs/Data Structures

Important APIs include `structured.BufferizeToAllocationOp`, `DecomposeOp`, `FuseIntoContainingOp`, `FuseOp`, `GeneralizeOp`, `InterchangeOp`, `MapCopyToThreadsOp`, `MatchOp`, `VectorizeOp`, `MultitileSizesOp`, `PadOp`, `ScalarizeOp`, `SplitOp`, `TileOp`, `TileToForallOp`, `VectorizeChildrenAndApplyPatternsOp`, interface matching enums, PDL transform helpers, and `constant_param`.

## Control Flow

The `create_sequence` decorator wraps each test body in a transform sequence, so each test receives a target handle and emits one structured transform form. The file walks through compact, typed, static, dynamic, param-driven, and attribute-rich variants for fusion, vectorization, padding, tiling, mapping, and matching.

## Dependencies

Dependencies are `functools`, `typing.Callable`, `mlir.ir`, `mlir.dialects.transform`, `pdl`, `transform.structured`, `transform.pdl`, and `transform.extras.constant_param`.

## Integration Points

This is the main Python contract for emitting structured transform scripts. It connects transform handles, PDL matching, dynamic params, and structured operation-specific attributes.

## Risks

The file covers many overloads with optional parameters; small signature changes can affect several builders. Dynamic tile sizes and packed/static size forms require careful type and attribute normalization. The test emits IR but does not apply transformations to payloads.

## Test/Build Signals

The FileCheck run checks each emitted structured transform operation, including attributes for tile sizes, loop types, mappings, vectorization options, and match interfaces.
