# Research: sources/uclibc-ng/ldso/ldso/dl-hash.c

## Purpose
Maintains loaded-object symbol metadata and resolves symbol names through SysV and GNU ELF hash tables.

## Important APIs/Data Structures
Exports `_dl_symbol_tables`, `_dl_handles`, `_dl_add_elf_hash_table`, `and _dl_find_hash. Internal helpers include _dl_gnu_hash`, `_dl_elf_hash`, `check_match`, `_dl_lookup_gnu_hash`, `and _dl_lookup_sysv_hash. Uses struct elf_resolve`, `struct r_scope_elem`, `struct symbol_ref`, `ElfW(Sym)`, `GNU hash bloom data`, `SysV buckets/chains`, `and dynamic_info`.

## Control Flow
When an object is loaded, `_dl_add_elf_hash_table` allocates and links an `elf_resolve`, records dynamic pointers, and decodes GNU or SysV hash tables. `_dl_find_hash` walks scope lists, enforces local/global visibility rules, skips executable symbols for copy relocations, looks up candidates by GNU or SysV hash, checks symbol type/visibility/name, and returns relocated symbol values or TLS offsets.

## Dependencies
Depends on `_dl_malloc`, `_dl_strdup`, `_dl_loaded_modules`, `DL_FIND_HASH_VALUE`, relocation class flags, and optional DSBT/FDPIC/TLS macros.

## Integration Points
Called by relocation interpreters, lazy resolvers, `dlsym`-style paths, and loader object registration.

## Risks
Scope filtering is subtle for `RTLD_GLOBAL`, local dependency lists, protected symbols, copy relocations, and TLS symbols. Hash table corruption would lead to invalid symbol access.

## Test/Build Signals
Runtime tests should cover SysV-only, GNU-only, and both-hash DSOs; protected symbols; weak symbols; copy relocation lookup; TLS symbols; and local versus global `dlopen` scopes.
