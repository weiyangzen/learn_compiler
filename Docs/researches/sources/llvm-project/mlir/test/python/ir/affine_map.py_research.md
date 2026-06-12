# Research: sources/llvm-project/mlir/test/python/ir/affine_map.py

## Purpose

`affine_map.py` tests Python bindings for MLIR affine map construction, derived maps, properties, expression access, symbol compression, replacement, hashing, and capsule interop.

## Important APIs/Data Structures

Important APIs include `AffineMap.get`, `get_empty`, `get_constant`, `get_identity`, `get_minor_identity`, `get_permutation`, `get_submap`, `get_major_submap`, `get_minor_submap`, `compress_unused_symbols`, `replace`, `results`, map properties such as permutation/minor identity checks, `_CAPIPtr`, and `_CAPICreate`.

## Control Flow

The `run` harness creates a context and checks for leaks after GC. Tests construct valid and invalid maps, catch expected exceptions, derive submaps from identity maps, inspect dimensional/symbol/result properties, iterate result expressions, compress symbol lists across maps, replace expressions, and verify hash behavior.

## Dependencies

Dependencies are `gc` and `mlir.ir` affine map/expression bindings.

## Integration Points

The file validates the map side of MLIR's affine Python API, which is used by dialect builders and transformation scripts that need indexing maps.

## Risks

Map construction must reject invalid expressions and permutations while preserving context ownership. Symbol compression and replacement are easy to regress because they rewrite map internals and symbol counts.

## Test/Build Signals

FileCheck validates printed maps and expected exception text; Python assertions validate equality, properties, hashing, and no leaked contexts.
