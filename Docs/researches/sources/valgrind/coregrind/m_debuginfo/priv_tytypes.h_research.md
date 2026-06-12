# Research: sources/valgrind/coregrind/m_debuginfo/priv_tytypes.h

## Purpose

`priv_tytypes.h` defines the private representation of source-level types used by Valgrind's DWARF variable/type reader. It models base types, pointers, references, typedefs, structs/unions, enums, arrays, function types, qualifiers, fields, bounds, atoms, indirections, unknowns, and void.

## Important APIs/data structures

- `TyEntTag` enumerates all type-entry variants, from `Te_EMPTY` and `Te_UNKNOWN` through `Te_TyBase`, `Te_TyPtr`, `Te_TyStOrUn`, `Te_TyEnum`, `Te_TyArray`, and `Te_TyVoid`.
- `TyEnt` stores a `cuOff` key, tag, and tag-specific payload. References to other entries use `UWord` CU offsets; arrays of references use `XArray*`.
- Field payloads include name, referenced type, either a location expression or fixed offset, location length, and struct/class flag.
- Struct/union payloads store name, size, referenced type, field-reference array, completeness, and struct-versus-union flag.
- Enum payloads store name, size, and atom references; array payloads store element type and bound references.
- `ML_(TyEnt__is_type)`, `ML_(pp_TyEnt)`, `ML_(pp_TyEnts)`, and `ML_(pp_TyEnt_C_ishly)` classify and print entries.
- `ML_(TyEnt__cmp_by_cuOff_only)` and `ML_(TyEnt__cmp_by_all_except_cuOff)` support sorting/deduplication.
- `ML_(TyEnt__make_EMPTY)` frees nested allocations and resets an entry.
- `ML_(sizeOfType)` returns `MaybeULong` for known/unknown type size.
- `ML_(describe_type)` describes the field/type path for an offset within a type.
- `TyEntIndexCache` is a 4096-entry, two-way lookup cache for `ML_(TyEnts__index_by_cuOff)`.

## Control flow

The DWARF DIE reader creates `TyEnt` records keyed by cooked CU offsets and stores them in `DebugInfo::admin_tyents`. After collection and sorting by CU offset, lookup operations use `ML_(TyEnts__index_by_cuOff)` with `TyEntIndexCache` to resolve references quickly. Higher-level queries compute sizes or describe offsets by chasing referenced type entries. During `DebugInfo` teardown, each entry must be emptied to release names, arrays, and location payloads.

## Dependencies

The header includes `pub_core_basics.h` for `UWord`, `pub_core_xarray.h` for `XArray`, and `priv_misc.h` for `MaybeULong`. It also relies on DWARF concepts such as CU offsets and type references that are coordinated with `priv_d3basics.h` and the DWARF readers.

## Integration points

`priv_storage.h` stores arrays of `TyEnt` in `DebugInfo::admin_tyents` and variables reference types by `typeR` CU offset. `priv_readdwarf3.h`'s reader is the primary producer. Public variable/type inspection paths consume `ML_(sizeOfType)` and `ML_(describe_type)` results to explain memory addresses in source-level terms.

## Risks

- Many payload fields own heap memory; incomplete cleanup causes leaks, while double-emptying or shallow copies can corrupt ownership.
- CU-offset references require sorted unique `TyEnt` arrays; duplicate offsets are asserted against in lookup.
- Type graphs can include indirections and incomplete types, so size and offset descriptions must handle unknowns and cycles gracefully.
- The cache must be invalidated whenever the underlying sorted array changes.
- Field location expressions and fixed offsets share a union controlled by `nLoc`; callers must honor that convention.

## Test/build signals

Useful signals include variable/type lookup tests, struct field offset descriptions, enum and array handling, typedef/qualifier chains, unknown or incomplete type handling, cache hit/miss correctness, and leak checks during `DebugInfo` teardown. Large DWARF type graphs should stress the lookup cache.
