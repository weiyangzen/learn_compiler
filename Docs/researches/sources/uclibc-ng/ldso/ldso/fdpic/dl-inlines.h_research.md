# Research: sources/uclibc-ng/ldso/ldso/fdpic/dl-inlines.h

## Purpose
Provides generic FDPIC inline helpers for load maps, function descriptors, function-descriptor hash tables, and address lookup normalization.

## Important APIs/Data Structures
Defines `__dl_init_loadaddr_map`, `__dl_init_loadaddr`, `__dl_init_loadaddr_hdr`, `__dl_update_loadaddr_hdr`, `__dl_loadaddr_unmap`, `__dl_addr_in_loadaddr`, `_dl_funcdesc_for`, `and _dl_lookup_address. Uses struct elf32_fdpic_loadaddr`, `struct elf32_fdpic_loadmap`, `struct funcdesc_value`, `and struct funcdesc_ht`.

## Control Flow
Load-map helpers validate kernel maps, allocate segment arrays, append or replace mapped segments, and unmap/free them. `_dl_funcdesc_for` lazily creates a per-module hash table, reuses existing descriptors by entry point, or allocates a new descriptor. `_dl_lookup_address` maps function descriptor addresses back to entry points for `dladdr`-style lookups.

## Dependencies
Depends on `inline-hashtab.h`, `_dl_malloc`, `_dl_free`, `_dl_munmap`, `_dl_exit`, `_dl_loaded_modules`, and FDPIC relocation pointer support.

## Integration Points
Included by FDPIC architecture sysdep headers and used by FR-V/Blackfin FDPIC relocation interpreters and symbol lookup macros.

## Risks
Function descriptor hash-table lifetime must match library unmapping. Incorrect GOT value association would create descriptors for the wrong module.

## Test/Build Signals
Runtime validation includes repeated `dlsym on functions returning stable descriptors`, `dladdr on descriptors resolving to code addresses`, `and dlclose` freeing descriptor tables.
