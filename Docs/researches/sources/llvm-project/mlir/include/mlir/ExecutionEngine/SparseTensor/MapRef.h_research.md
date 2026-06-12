# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/SparseTensor/MapRef.h

## Purpose

`MapRef.h` defines a compact non-owning representation of sparse tensor dimension-to-level and level-to-dimension maps.

## Important APIs and Data Structures

`MapRef` stores dimension rank, level rank, non-owning `dim2lvl` and `lvl2dim` arrays, and an `isPermutation` flag. Public methods are `pushforward`, `pushbackward`, `getDimRank`, and `getLvlRank`. Private helpers detect permutation maps and restricted affine forms: floor, mod, and multiply reconstruction.

## Control Flow

For permutation maps, pushforward and pushbackward are direct indexed copies. For restricted affine maps, pushforward computes floor and modulo level coordinates when encoded, while pushbackward reconstructs dimension coordinates with multiplication/addition patterns.

## Dependencies

It depends on fixed-width integer types and assertions. The constructor and helper implementations are provided elsewhere.

## Integration Points

Sparse tensor file reading uses `MapRef` to transform external dimension coordinates into storage level coordinates. Storage construction and buffer reading rely on the same mapping semantics.

## Risks

The arrays are non-owning and must outlive the `MapRef`. Only permutations and a restricted affine subset are supported. Incorrect map encoding can corrupt coordinate conversion without changing the file reader's outer control flow.

## Test/Build Signals

Signals include unit tests for permutation pushforward/backward, floor/mod split maps, multiply reconstruction maps, rank mismatch assertions, and sparse tensor reader tests that validate mapped coordinates.
