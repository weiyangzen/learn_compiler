# Research: sources/nasm/include/rbtree.h

## Purpose
`rbtree.h` declares NASM's intrusive red-black tree keyed by 64-bit values.

## Important APIs/Data Structures
- `struct rbtree` contains a `key` and metadata with left/right pointers and flags.
- Flags encode node color and threaded predecessor/successor uplinks.
- `rb_insert()` inserts a preinitialized node and returns the new root.
- Search APIs: `rb_search()` for greatest key <= query and `rb_search_exact()` for exact key.
- Traversal APIs: `rb_prev`, `rb_next`, `rb_first`, `rb_last`, `rb_left`, and `rb_right`.

## Control Flow
Users embed `struct rbtree` inside a larger object, initialize its key and zero metadata, insert into a root pointer, then use search/traversal helpers and `container_of()` to recover the owner object.

## Dependencies
It includes `compiler.h` for attributes, booleans, and `container_of`.

## Integration Points
`dbginfo.h` embeds `struct rbtree` in `debug_macro_addr` to store macro address ranges by segment. Other subsystems can use it for ordered maps without separate node allocation.

## Risks
The structure is intrusive: nodes cannot be blindly copied or inserted into multiple trees. The flags distinguish real child links from threaded uplinks; direct access to `left`/`right` must use `rb_left`/`rb_right` when callers only want real children.

## Test/Build Signals
Unit tests should insert ordered, reverse, and random keys; verify exact and floor searches; walk forward/backward; and destroy trees using safe traversal patterns.
