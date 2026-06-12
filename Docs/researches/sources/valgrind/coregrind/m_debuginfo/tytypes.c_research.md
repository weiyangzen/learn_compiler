# Research: sources/valgrind/coregrind/m_debuginfo/tytypes.c

## Purpose

`tytypes.c` implements representation helpers for source-level type entries used by Valgrind debuginfo. It classifies, prints, indexes, compares, frees, sizes, and describes `TyEnt` records produced by type readers, especially DWARF-derived type information used for variable descriptions.

## Important APIs and Data Structures

- `ML_(TyEnt__is_type)()` distinguishes true type entries from atoms, fields, bounds, unknowns, and indirections.
- Debug printing APIs are `ML_(pp_TyEnt)()`, `ML_(pp_TyEnts)()`, and `ML_(pp_TyEnt_C_ishly)()`.
- Lookup APIs are `ML_(TyEntIndexCache__invalidate)()` and `ML_(TyEnts__index_by_cuOff)()`. The optional cache is a two-way direct-mapped cache keyed by compilation-unit offset.
- Ordering APIs are `ML_(TyEnt__cmp_by_cuOff_only)()` and `ML_(TyEnt__cmp_by_all_except_cuOff)()`.
- Lifecycle API `ML_(TyEnt__make_EMPTY)()` frees heap-owned subobjects and resets an entry while preserving `cuOff`.
- Size and description APIs are `ML_(sizeOfType)()` and `ML_(describe_type)()`.
- Important entry tags include `Te_EMPTY`, `Te_INDIR`, `Te_UNKNOWN`, `Te_Atom`, `Te_Field`, `Te_Bound`, `Te_TyBase`, `Te_TyPtr`, `Te_TyRef`, `Te_TyPtrMbr`, `Te_TyRvalRef`, `Te_TyTyDef`, `Te_TyStOrUn`, `Te_TyEnum`, `Te_TyArray`, `Te_TyFn`, `Te_TyQual`, and `Te_TyVoid`.
- `MaybeULong` represents a known or unknown byte size.

## Control Flow

Type classification and printing are tag-driven switch statements. `ML_(pp_TyEnt)()` prints raw internal forms, while `ML_(pp_TyEnt_C_ishly)()` recursively follows referenced type entries and prints a C-like spelling for common base, pointer, reference, enum, struct/union, array, typedef, qualifier, function, and void types. Array printing resolves bound entries with `pp_TyBound_C_ishly()`.

`ML_(TyEnts__index_by_cuOff)()` expects the `XArray` of `TyEnt` records to be sorted by `cuOff`. It first probes the optional two-way cache; on miss it performs `VG_(lookupXA)()` using a key with the requested `cuOff`, asserts uniqueness, and inserts the found entry into the cache.

Comparison by all fields uses helper comparators for words, signed longs, booleans, bytes, integers, `XArray` lists of `UWord`, byte vectors, and nullable strings. The comparator ignores `cuOff`, making it suitable for detecting semantically equivalent type entries across different offsets.

`ML_(TyEnt__make_EMPTY)()` frees tag-specific owned memory such as names, location byte vectors, field/reference arrays, enum atom arrays, and array bound arrays. It then zeroes the entry, restores the original `cuOff`, and sets `tag` to `Te_EMPTY`.

`ML_(sizeOfType)()` recursively computes byte size. Base, pointer/reference, complete struct/union, enum, and known-bound arrays produce known sizes. Qualifiers and typedefs forward to their referenced type. Unknowns, incomplete structs/unions, void, and arrays with unknown bounds produce an unknown `MaybeULong`.

`ML_(describe_type)()` walks into a type at a byte offset and returns an `XArray` string such as field and array-index suffixes plus a residual offset. It recursively descends into structs and simple one-dimensional zero-based arrays when it can determine field offsets and element sizes. Field locations may be constant offsets or evaluated DWARF expressions.

## Dependencies

The file depends on Valgrind basics, debuginfo declarations, assertions, libc helpers, printing, and xarrays. Private dependencies are `priv_misc.h`, `priv_d3basics.h`, and `priv_tytypes.h`. `ML_(describe_type)()` uses `ML_(evaluate_Dwarf3_Expr)()` and `GXResult` handling from the DWARF expression layer when a field position is encoded as a location expression rather than a direct offset.

## Integration Points

Type readers populate sorted `XArray` collections of `TyEnt` records. Storage code calls `ML_(TyEnts__index_by_cuOff)()`, `ML_(TyEnt__is_type)()`, `ML_(sizeOfType)()`, and `ML_(pp_TyEnt_C_ishly)()` when validating and displaying variables in `storage.c`. The `describe_type()` result is intended for address-to-field explanations, where a data-object type and byte offset need to be converted into a human-readable path through fields and array elements.

## Risks

- Lookup assumes the type array is sorted by `cuOff` and contains no duplicate offsets; violations assert.
- Many recursive paths assert that referenced entries exist and have expected tags, so malformed or partially loaded type graphs can abort.
- `ML_(sizeOfType)()` can recurse through typedefs, qualifiers, arrays, and referenced types without explicit cycle detection.
- Array size multiplication does not perform overflow checks in `mul_MaybeULong()`.
- `ML_(describe_type)()` handles only common C-like cases. It stops early for unions, many array shapes, unknown field sizes, non-address field-location expressions, and unknown referenced types.
- Field location expression evaluation passes a zero data bias with a comment explaining the limitation; expressions requiring address bias are not represented accurately here.
- Ownership in `ML_(TyEnt__make_EMPTY)()` is tag-specific. Any new `TyEnt` variant or heap-owned member must be added to avoid leaks or double-free risks.

## Test and Build Signals

Build signals include exhaustive switch coverage for all `TyEnt` tags and successful compilation with the private type definitions. Runtime tests should cover cache hits and misses, duplicate `cuOff` assertion behavior in debug builds, printing of all tag variants, comparison of nullable names and nested `XArray` references, freeing each tag's owned allocations, size computation for typedefs, qualifiers, pointers, complete/incomplete structs, enums, and multidimensional arrays, and `describe_type()` for nested structs, arrays, unknown fields, and DWARF-expression field locations.
