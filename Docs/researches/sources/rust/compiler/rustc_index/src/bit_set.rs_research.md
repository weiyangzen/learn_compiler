# Research: sources/rust/compiler/rustc_index/src/bit_set.rs

## Purpose

This file implements compiler bit-set and bit-matrix primitives over typed indices. It provides dense, chunk-compressed, mixed, growable, dense-matrix, and sparse-matrix representations for set membership and relation computations.

## Important APIs/Data Structures

Core types are `DenseBitSet<T>`, `ChunkedBitSet<T>`, `MixedBitSet<T>`, `GrowableBitSet<T>`, `BitMatrix<R, C>`, and `SparseBitMatrix<R, C>`. `BitRelations<Rhs>` defines `union`, `subtract`, and `intersect`. Internal structures include `Chunk::{Zeros, Ones, Mixed}`, `BitIter`, `ChunkedBitIter`, and word helpers around `u64` words.

## Control Flow

Dense sets map indices to word/mask pairs and update words directly. Chunked sets split domains into 2048-bit chunks and switch chunks between all-zero, all-one, and mixed `Rc<[Word; 32]>` forms as bits change. Mixed sets choose dense storage for domains up to one chunk and chunked storage beyond that. Matrices flatten rows into word ranges; sparse matrices instantiate row bitsets lazily.

## Dependencies

The module depends on `Idx`, `IndexVec`, standard range bounds, `Rc`, and optional nightly serialization derives from `rustc_macros`.

## Integration Points

These structures support compiler dataflow, reachability, constraint, and domain-set computations. `SparseBitMatrix` integrates directly with `IndexVec` and the generic `BitRelations` trait.

## Risks

Most operations assert matching domains and in-domain indices. Excess final-word bits must be cleared after fill or complement-like operations. Chunk invariants rely on accurate `ones_count`, zeroed unused words, and correct `Rc::make_mut` usage.

## Test/Build Signals

The companion tests cover dense iteration, union-not, chunk transitions, bulk set operations, growable behavior, matrices, range insertion, last-set lookup, contains-any, and benches for dense operations.
