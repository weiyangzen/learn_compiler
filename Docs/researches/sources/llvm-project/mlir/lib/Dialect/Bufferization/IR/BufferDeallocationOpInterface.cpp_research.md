# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/IR/BufferDeallocationOpInterface.cpp

## Purpose
Implements generated deallocation interfaces plus ownership/liveness utilities used by ownership-based buffer deallocation.

## Important APIs/data structures
Generated interface code is included from `BufferDeallocationOpInterface.cpp.inc`. Handwritten types include `Ownership`, `DeallocationState`, and `ValueComparator`. Important functions include `DeallocationState::updateOwnership`, `getLiveMemrefsIn`, `getMemrefWithUniqueOwnership`, `getMemrefsToRetain`, `getMemrefsAndConditionsToDeallocate`, and `deallocation_impl::insertDeallocOpForReturnLike`.

## Control Flow
`Ownership` is a small lattice with uninitialized, unique, and unknown states; combining unique indicators preserves uniqueness only when indicators are equal constants or equal values. `DeallocationState` tracks ownership per `(Value, Block)`, values pending deallocation per block, liveness, and value remapping after IR rewrites. At return-like terminators, it collects dealloc candidates, retain candidates, inserts `bufferization.dealloc`, resets retained ownership, and returns updated ownership indicators for memref operands.

## Dependencies
Uses Bufferization IR, MemRef dialect, MLIR liveness, type utilities, set operations, and generated interface code.

## Integration Points
Ownership-based deallocation passes rely on these helpers through the public interface header. `bufferization.dealloc` canonicalization and lower-deallocation passes consume the IR emitted here.

## Risks
Ownership precision determines whether extra clones are inserted or whether deallocation is rejected. The file handles stale liveness values through `valueMapping`; missing mappings can miscompute retain sets. Base-buffer extraction through `memref.extract_strided_metadata` is required because dealloc must receive the original allocation base.

## Test/build signals
Build requires generated interface includes. Tests should cover ownership joins, cloned unknown ownerships, function returns, block liveness retain sets, unranked memrefs, and deterministic ordering of retained/deallocated values.
