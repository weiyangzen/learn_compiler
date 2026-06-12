# Research: sources/valgrind/coregrind/m_xarray.c

## Purpose

`m_xarray.c` implements `XArray`, a generic growable contiguous array used by Valgrind core code. It supports caller-supplied allocation, cloning, appending elements or bytes, sorting, binary lookup, index removal/insertion/replacement, raw-content access, printf-style byte appends, and string membership checks for arrays of strings.

## Important APIs and Data Structures

- `struct _XArray` stores allocator/deallocator callbacks, cost-center string, optional comparator, element size, backing array, used capacity, total capacity, and sorted flag.
- Creation/lifetime APIs: `VG_(newXA)()`, `VG_(cloneXA)()`, and `VG_(deleteXA)()`.
- Sizing and mutation APIs: `VG_(hintSizeXA)()`, `VG_(addToXA)()`, `VG_(addBytesToXA)()`, `VG_(dropTailXA)()`, `VG_(dropHeadXA)()`, `VG_(removeIndexXA)()`, `VG_(insertIndexXA)()`, and `VG_(replaceIndexXA)()`.
- Access/search APIs: `VG_(indexXA)()`, `VG_(sizeXA)()`, `VG_(setCmpFnXA)()`, `VG_(sortXA)()`, `VG_(lookupXA)()`, `VG_(lookupXA_UNSAFE)()`, and `VG_(getContentsXA_UNSAFE)()`.
- Utility APIs: `VG_(xaprintf)()` appends formatted characters to a byte array, and `VG_(strIsMemberXA)()` scans an array of `HChar*`.

## Control Flow

Creation validates allocator and element-size assumptions, initializes an empty array, and leaves capacity at zero. `ensureSpaceXA()` grows capacity when used size reaches total size, using larger initial capacities for 1- and 2-byte elements and a roughly 1.5x growth policy afterward. Append/copy operations ensure capacity, copy bytes into position, increment used size, and mark the array unsorted.

Sorting requires a comparator and sets the sorted flag. Safe lookup requires the stored comparator and `sorted == True`; unsafe lookup accepts an explicit comparator and performs binary search, expanding to the first/last matching element for duplicate-equivalent keys. Drop/remove/insert operations maintain contiguous storage through `memcpy` or `memmove`.

## Dependencies

The file depends on core basics, libc memory/string/formatting helpers, assertions, and the public `pub_core_xarray.h` type/API declarations. It relies on caller-provided no-fail allocation and free functions for storage ownership.

## Integration Points

`XArray` is used by other core modules needing compact growable vectors, including `m_transtab.c` for chaining edge overflow arrays and host extent lookup. Its comparator/sort/lookup functions support binary-search use cases where the caller owns ordering semantics.

## Risks

`lookupXA_UNSAFE()` assumes the array is sorted according to the supplied comparator but does not verify it. `getContentsXA_UNSAFE()` exposes the raw backing pointer, so later mutations can invalidate external assumptions. Mutations mark arrays unsorted but removals and drops do not explicitly clear the flag; this is safe for order-preserving removals but important for callers to understand. Size and index types are signed `Word`, and the implementation relies on assertions to catch negative or overflowing use. `strIsMemberXA()` assumes elements are `HChar*`.

## Test and Build Signals

Signals include clean builds with the public header, append/growth across element sizes, cloning without unused-capacity copying, sorted duplicate lookups returning correct first/last indices, head/tail drops, insert/remove/replace preserving contents, `xaprintf()` producing expected byte sequences, and assertion failures for invalid indices or unsorted safe lookup.
