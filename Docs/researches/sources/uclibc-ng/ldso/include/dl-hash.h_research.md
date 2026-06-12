# Research: sources/uclibc-ng/ldso/include/dl-hash.h

## Purpose
Defines core dynamic-loader module, scope, and symbol lookup data structures.

## Important APIs/Data Structures
Defines `struct init_fini`, `struct dyn_elf`, `struct symbol_ref`, `struct r_scope_elem`, `and the central struct elf_resolve. elf_resolve stores load address`, `library name`, `dynamic section`, `link list pointers`, `TLS metadata`, `symbol scopes`, `hash table data`, `dynamic info`, `program headers`, `RELRO region`, `device/inode identity`, `and optional FDPIC/DSBT fields. Declares _dl_symbol_tables`, `_dl_loaded_modules`, `_dl_handles`, `_dl_add_elf_hash_table`, `and _dl_find_hash`.

## Control Flow
No runtime code is implemented here, but data layout drives loader control flow: objects are linked through module lists, scoped lookup walks `r_scope_elem`, and relocation code queries `_dl_find_hash` into `symbol_ref`.

## Dependencies
Depends on ELF types, `DL_LOADADDR_TYPE`, `DYNAMIC_SIZE`, TLS configuration, and architecture feature macros provided by surrounding ldso headers.

## Integration Points
This header is included by `ldso.h`, generic loader code, and all architecture relocation interpreters. Debuggers depend on the leading fields of `struct elf_resolve`.

## Risks
The leading field order of `struct elf_resolve` is explicitly debugger-sensitive. Conditional fields make ABI/layout configuration-dependent. TLS, GNU hash, FDPIC, and DSBT fields must remain consistent with users in relocation and close/unmap paths.

## Test/Build Signals
Cross-config builds with TLS, GNU hash, FDPIC/DSBT, and debug support are important. Runtime tests should exercise `dlopen`, `dlclose`, symbol interposition, local/global scopes, and init/fini ordering.
