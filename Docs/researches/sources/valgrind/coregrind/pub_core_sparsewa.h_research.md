# Research: sources/valgrind/coregrind/pub_core_sparsewa.h

## Purpose
Provides the core-facing include for a sparse word array implemented as a radix tree.

## Important APIs/Data Structures
No core-only declarations are present; sparse array types and functions come from `pub_tool_sparsewa.h`.

## Control Flow
This header has no local control flow. The implementation maps host-word indices to host-word values using a 256-way radix tree.

## Dependencies
Depends on `pub_tool_sparsewa.h`.

## Integration Points
Used by modules needing sparse, word-indexed storage without dense allocation over the whole address/key space.

## Risks
Depth differs by word size: four levels on 32-bit and eight on 64-bit platforms. Boundary and allocation behavior must be tested in the implementation.

## Test/Build Signals
Sparse array tests should cover zero/default values, high indices, repeated updates, deletion/reset if supported, and 32/64-bit depth behavior.
