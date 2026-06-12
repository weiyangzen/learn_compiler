# Research: sources/valgrind/include/pub_tool_xarray.h

## Purpose

This header defines the public tool interface for `XArray`, an expandable array of fixed-size elements. It provides amortized constant-time append, sorting and binary lookup with caller-selected comparison functions, indexed mutation, cloning, raw-content access, and convenience string/byte helpers. The data structure is generic over element size and stores element copies, not caller-owned element pointers unless the element type itself is a pointer.

## Important APIs and Data Structures

- `struct _XArray` is opaque; callers manage it with `VG_(newXA)` and `VG_(deleteXA)`.
- `XACmpFn_t` is the comparison callback type used by sorting and lookup.
- Mutation APIs include `VG_(addToXA)`, `VG_(addBytesToXA)`, `VG_(dropTailXA)`, `VG_(dropHeadXA)`, `VG_(removeIndexXA)`, `VG_(insertIndexXA)`, and `VG_(replaceIndexXA)`.
- Ordering APIs are `VG_(setCmpFnXA)`, `VG_(sortXA)`, `VG_(lookupXA)`, and `VG_(lookupXA_UNSAFE)`.
- Inspection and access APIs include `VG_(sizeXA)`, `VG_(indexXA)`, `VG_(getContentsXA_UNSAFE)`, `VG_(cloneXA)`, `VG_(hintSizeXA)`, `VG_(xaprintf)`, and `VG_(strIsMemberXA)`.

## Control Flow

A caller creates an array with a fixed element size and allocator callbacks. Elements are appended or inserted by copy. If lookup is needed, the caller sets a comparison function, sorts the array, then performs binary searches. Changing the comparator or replacing an element marks the array unsorted, requiring a fresh sort before safe lookup. `lookupXA_UNSAFE` bypasses the internal sortedness check and uses a supplied comparator directly; it is only safe if the actual contents are already totally ordered under that comparator. Indexing returns an internal element address that can be invalidated by later growth, sorting, or insertion.

## Dependencies

The header includes `pub_tool_basics.h` for `Word`, `Bool`, `HChar`, allocation function typedefs, and `PRINTF_CHECK`. It delegates memory allocation and release to `Alloc_Fn_t` and `Free_Fn_t`. Sorting and lookup depend on caller comparison functions with stable total-order behavior.

## Integration Points

`XArray` is a general utility for Valgrind tools needing growable buffers, sorted tables, or dynamic string construction. `VG_(addBytesToXA)` and `VG_(xaprintf)` make it useful as an append-only byte/string buffer, while `VG_(strIsMemberXA)` targets arrays of `HChar*`. The unsafe raw content accessor is an integration point for performance-sensitive consumers that need tight loops without per-access bounds checks.

## Risks

- Raw element pointers from `VG_(indexXA)` or `VG_(getContentsXA_UNSAFE)` become stale after append, insert, or sort operations that relocate storage.
- `lookupXA_UNSAFE` can loop indefinitely if the provided comparator does not match the array's actual ordering.
- `VG_(sortXA)` requires a comparison function; callers that forget to set one will hit a fatal assertion.
- `VG_(dropHeadXA)`, `VG_(removeIndexXA)`, and `VG_(insertIndexXA)` are linear-time operations and can be expensive for large arrays.
- `VG_(xaprintf)` does not append a zero terminator, so treating the buffer as a C string without adding one is unsafe.

## Test and Build Signals

Build checks should verify generic use with different element sizes and byte arrays. Behavioral tests should cover growth, `hintSizeXA` before insertion, comparator changes invalidating sortedness, lookup ranges for duplicate keys, unsafe lookup with a matching comparator, index bounds assertions, head/tail drops, insert/remove slide behavior, replacement marking the array unsorted, clone independence, and non-terminated `xaprintf` output.
