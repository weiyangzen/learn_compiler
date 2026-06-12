# Research: sources/yasm/libyasm/hamt.c

## Purpose

`hamt.c` implements a hash array mapped trie for string-keyed storage with optional case-insensitive lookup. It supports insertion with replacement policy, search, traversal by insertion order, iteration over entries, and destruction.

## Important APIs/Data Structures

- `HAMTEntry` stores the original key pointer, owned data pointer, and insertion-order `STAILQ` link.
- `HAMTNode` stores either a leaf hash/key plus entry pointer or a bitmap plus subtrie pointer encoded in `BaseValue`.
- `HAMT` owns the root table of 32 nodes, the insertion-order entry queue, error hook, hash/rehash functions, and key comparator.
- Pointer-tag macros `IsSubTrie`, `SetSubTrie`, `SetValue`, and `GetSubTrie` use the low bit of `BaseValue` to distinguish subtries from values.
- Hash functions have case-sensitive and case-insensitive variants; rehash functions incorporate trie level after 32-bit key chunks are exhausted.

## Control Flow

Creation allocates a 32-node root table, clears it, records the error hook, and selects hash/comparison functions. Insertion hashes the key and starts at the low five bits. Empty nodes become leaf nodes immediately. Matching leaf nodes either replace existing data or discard incoming data according to `*replace`. Colliding leaves are expanded into subtries until their next five-bit key parts differ; if more than 32 key bits are consumed, both keys are rehashed for the deeper level.

For existing subtries, insertion uses the bitmap to check whether a child slot exists. Missing slots cause allocation of a larger compact child array, insertion of the new child at the popcount-derived position, and replacement of the old subtrie. Search follows the same keypart/bitmap path and returns only when a leaf hash and comparator both match.

Destruction first deletes insertion-order entries and their data, then recursively frees subtrie arrays from the root.

## Dependencies

- `util.h` supplies allocation, `BitCount`, queue support, string helpers, and diagnostics macro support.
- `coretype.h` provides common declarations.
- `hamt.h` declares the opaque API.
- Case-insensitive mode uses `tolower()` and `yasm__strcasecmp`.

## Integration Points

The HAMT is a generic symbol/module/name lookup primitive for libyasm subsystems that need efficient string-keyed storage while also retaining traversal order. Callers supply data destructors and an internal-error hook, commonly `yasm_internal_error_`.

## Risks

- Pointer tagging assumes data and subtrie pointers are at least 2-byte aligned; the code calls the error hook if low-bit alignment assumptions fail.
- Key strings are stored as dependent pointers, not copied, so callers must keep key storage alive for the HAMT lifetime or until replacement.
- Insert replacement semantics depend on both input `*replace` and returned data; misuse can delete unexpected data.
- Recursive destruction and deeply colliding keys may stress stack and allocation behavior.
- Case-insensitive hashing calls `tolower()` on `char` values directly, which can be undefined for negative signed chars outside EOF.

## Test/Build Signals

Expected tests should cover insert/search, duplicate insert with and without replacement, traversal order, case-insensitive lookup, collision expansion, and destruction callbacks. Build signals include clean compilation on platforms where pointer alignment supports low-bit tagging.
