# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/config.py

## Purpose
Converts OpDSL AST definitions into YAML-serializable structured op configs with affine maps, operands, iterators, and assignments.

## Important APIs/Data Structures
`OperandDefConfig`, `LinalgIndexingMapsConfig`, `LinalgStructuredOpConfig`, `LinalgOpConfig.from_linalg_op_def`.

## Control Flow
Collects read/write uses, validates or infers domain, builds shape/indexing maps, normalizes dim/symbol counts, propagates maps to operands, derives iterator types, resolves indices, and records `ScalarAssign` values.

## Dependencies
MLIR affine map classes, comprehension AST, YAML helpers, and `AffineBuildState`.

## Integration Points
Used by `dump_oplib.py` for YAML and by `dsl.py`/`emitter.py` before IR emission.

## Risks
Only one comprehension and static indexing-map style are supported; inferred domain order can be ambiguous; conflicting multi-use maps are rejected.

## Test/Build Signals
Generate configs for all core named ops and test failures for domain mismatch, conflicting maps, and missing indexing maps.
