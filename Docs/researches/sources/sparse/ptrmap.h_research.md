# Research: sources/sparse/ptrmap.h

## Purpose
`ptrmap.h` declares the untyped pointer-map implementation and provides a macro to create typed wrappers.

## Important APIs/Data Structures
- Forward declares `struct ptrmap`.
- `DECLARE_PTRMAP(name, ktype, vtype)` defines a nominal typed map struct and inline `name_add`, `name_update`, and `name_lookup` helpers.
- Untyped backend declarations are `__ptrmap_add()`, `__ptrmap_update()`, and `__ptrmap_lookup()`.

## Control Flow
The header has no independent runtime control flow. The generated inline helpers cast typed map pointers to `struct ptrmap **` or `struct ptrmap *` and delegate to `ptrmap.c`.

## Dependencies
No includes are needed. Users must supply pointer-compatible key and value types.

## Integration Points
- Allows subsystems to declare local typed maps without exposing the backend block structure.
- Integrates with allocator-backed map storage in `ptrmap.c`.

## Risks
- Type safety is shallow; the wrapper uses casts and cannot enforce key/value consistency across separately declared map names.
- Lookup returns `NULL` for both absent keys and present keys with `NULL` values.
- Generated `struct name` is only a placeholder layout and should not be inspected directly.

## Test/Build Signals
- Compile-time checks mainly verify that generated functions type-check at call sites.
- Runtime tests should use a declared typed map and verify add, update, lookup, missing lookup, and repeated updates.
