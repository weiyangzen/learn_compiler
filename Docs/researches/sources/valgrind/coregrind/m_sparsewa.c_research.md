# Research: sources/valgrind/coregrind/m_sparsewa.c

## Purpose

`m_sparsewa.c` implements `SparseWA`, a sparse array mapping machine-word keys to machine-word values. It is structured as a byte-indexed trie over the bytes of a `UWord`, so it supports sparse key spaces without allocating a dense table.

The implementation is allocator-parametric: callers provide allocation, deallocation, and a cost-center string when constructing the array.

## Important APIs and Data Structures

- `SparseWA`: public opaque object defined internally as `_SparseWA`. It stores allocator callbacks, the allocation cost center, the root node, and an iterator stack.
- `LevelN`: internal non-leaf trie node. It has a magic value, 256 child pointers, a live-child count, and a `level` field. Levels are `3..1` on 32-bit and `7..1` on 64-bit.
- `Level0`: leaf node. It stores a magic value, 256 `UWord` values, a live-entry count, and a 256-bit `inUse` bitmap.
- `SWAStackElem`: iterator frame holding partial key, current child index, current node, and a resume label.
- Public API:
  - `VG_(newSWA)`
  - `VG_(deleteSWA)`
  - `VG_(lookupSWA)`
  - `VG_(addToSWA)`
  - `VG_(delFromSWA)`
  - `VG_(sizeSWA)`
  - `VG_(initIterSWA)`
  - `VG_(nextIterSWA)`

Helper functions include bitmap read/set/clear helpers, node constructors, recursive deletion, recursive size calculation, and iterator push/pop.

## Control Flow

`VG_(newSWA)` allocates and zeroes the top-level object and stores callbacks. The root is initially null.

`VG_(addToSWA)` lazily creates the root `LevelN` node at the highest byte level. It walks from the most significant key byte down to level 1, allocating `LevelN` children as needed. At level 1 it allocates a `Level0` child for the final byte bucket. The low byte indexes the leaf bitmap and value array. If the bit was clear, `nInUse` is incremented and the function returns `False`; if the key already existed, it overwrites the value and returns `True`.

`VG_(lookupSWA)` walks the same byte path without allocation. It returns `False` on any missing node or missing leaf bit; otherwise it writes the stored word to `valP`.

`VG_(delFromSWA)` walks the trie while recording visited `LevelN` nodes and child indexes. After clearing the leaf bit and returning the old value, it deallocates the `Level0` if empty and then walks back upward, removing empty parent nodes. If the whole trie becomes empty it sets `root` back to null.

Iteration is explicit-stack depth-first traversal. `VG_(initIterSWA)` clears the iterator stack and pushes the root if present. `VG_(nextIterSWA)` pops a saved state, dispatches via `resume_point`, and uses local labels/gotos to resume either leaf or non-leaf scanning after returning one key/value pair. Keys are reconstructed by shifting the partial key and appending byte indexes.

`VG_(deleteSWA)` recursively deallocates the whole trie and then the `SparseWA` object. `VG_(sizeSWA)` recursively sums leaf `nInUse` counts.

## Dependencies

This module includes only core basics, assertions, libc base utilities, and its public header. It relies on:

- `VG_(memset)` for initialization.
- `vg_assert` for structural invariants.
- Caller-supplied `alloc_nofail` and `dealloc`.
- Word-size assumptions through `sizeof(void*) - 1`, which determines the top trie level.

It does not depend on broader Valgrind scheduler, tool, signal, or address-space components.

## Integration Points

The integration boundary is `pub_core_sparsewa.h`, which exposes the opaque `SparseWA` API to other core modules. Callers control memory ownership by passing allocation callbacks, so the same structure can be charged to different Valgrind cost centers.

The module's iteration state is embedded in the `SparseWA` object, so users must not expect independent concurrent iterators over the same array.

## Risks

- Iteration is stateful and destructive to the iterator stack; interleaving mutations or multiple iterations on one `SparseWA` can produce surprising traversal results.
- The iterator stack has a fixed length of 8, matching the maximum depth for 64-bit words. This relies on the level calculation staying consistent with node depth.
- Magic values distinguish `LevelN` from `Level0` by reading the first word of a node; corrupted nodes will assert rather than fail gracefully.
- `VG_(delFromSWA)` assumes `oldV` is non-null when deleting an existing key.
- The trie allocates one 256-pointer node per populated byte prefix, so clustered high-byte patterns are efficient but pathological sparse distributions can still consume many nodes.

## Test/Build Signals

Focused tests should cover empty lookup/delete/size, first insertion, overwrite return value, deletion return value and pruning, full-depth 32-bit and 64-bit key paths, low-byte bitmap behavior, and iteration ordering/reconstruction.

Useful invariant checks are already present through `vg_assert`: node magic, node level, `nInUse` bounds, non-null allocator callbacks, and stack depth. Build coverage should compile both 32-bit and 64-bit targets because trie depth changes with pointer size.
