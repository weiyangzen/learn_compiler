# Research: sources/sparse/allocate.h

## Purpose
This header declares the blob allocator data model and macro interface for creating typed sparse allocators.

## Important APIs/data structures
Key structures are `allocation_blob`, `allocator_struct`, and `allocator_stats`. Public functions include allocation protection, bulk drop, single-entry free, allocation, stats, and reporting functions. Macros `DECLARE_ALLOCATOR`, `__DO_ALLOCATOR`, and `ALLOCATOR` generate typed allocation APIs and backing descriptors.

## Control flow
The macros produce per-type wrappers around the generic allocator. Callers use declarations from the header, while implementation files instantiate allocators with `ALLOCATOR(type, name)`.

## Dependencies
It depends on `compat.h` for `CHUNK` and low-level allocation contracts.

## Integration points
This header is included by modules that allocate tokens, symbols, expressions, statements, scopes, and linear IR nodes.

## Risks
The macro-generated APIs depend on exact type names and complete structure definitions at instantiation sites. Misusing `__free_*` with variable-sized objects can corrupt the freelist.

## Test/build signals
Compile errors reveal missing type declarations or mismatched allocator names. Runtime validation catches allocator misuse indirectly through parser and optimizer behavior.
