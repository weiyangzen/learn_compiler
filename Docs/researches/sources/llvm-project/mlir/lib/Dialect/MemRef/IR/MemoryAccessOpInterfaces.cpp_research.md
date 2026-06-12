# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/IR/MemoryAccessOpInterfaces.cpp

## Purpose

This file implements verification helpers for MemRef memory access interfaces. It ensures interface users that expose indexed accesses or indexed memory copies provide index lists whose lengths match the ranks of the memrefs being accessed.

## Important APIs/data structures

- `IndexedAccessOpInterface` models operations that access a single memref with indices.
- `IndexedMemCopyOpInterface` models operations that copy from a source memref/index tuple to a destination memref/index tuple.
- `detail::verifyIndexedAccessOpInterface(Operation *)` checks `getAccessedMemref()` and `getIndices()`.
- `detail::verifyIndexedMemCopyOpInterface(Operation *)` checks `getSrc()`, `getDst()`, `getSrcIndices()`, and `getDstIndices()`.
- Generated interface glue is included from `MemoryAccessOpInterfaces.cpp.inc`.

## Control Flow

Each verifier first dyn-casts the operation to the expected interface and fails if the op does not implement it. If the interface reports no concrete memref, verification succeeds because some operations may conditionally not access memory through a MemRef value.

For indexed access, the verifier compares the accessed memref rank with the number of indices. For indexed copy, it performs the same check independently for the source and destination. Mismatches produce operation errors that include the expected rank and actual index count.

## Dependencies

The file depends on MemRef interface declarations, MemRef IR types, and core MLIR `Operation`/`Value` APIs. It uses `MemRefType` rank information and MLIR diagnostic emission.

## Integration Points

These helpers back verifier hooks for operations that implement the memory access interfaces, including MemRef operations implemented in `MemRefOps.cpp`. They provide a common contract for downstream analyses and rewrites that rely on indexed accesses being rank-consistent before updating or reasoning about index vectors.

## Risks

The helpers intentionally accept null memref-like values from the interface. That is important for optional behavior but means interface implementers must be precise about when they return empty values. The verification only checks index count, not element type, bounds, memory effects, or aliasing behavior.

## Test/build signals

Build coverage comes from the MemRef IR library and generated interface include. Tests should include valid and invalid indexed access operations, invalid source and destination index counts for copy-like operations, and interface implementers that intentionally return no memref.
