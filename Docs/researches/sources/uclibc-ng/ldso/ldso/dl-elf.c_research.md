# Research: sources/uclibc-ng/ldso/ldso/dl-elf.c

## Purpose
Implements core ELF shared-library loading, search-path resolution, memory mapping, dynamic-section parsing, RELRO/TEXTREL handling, TLS metadata capture, GOT initialization, DSBT setup, relocation fixups, and minimal loader diagnostics.

## Important APIs/Data Structures
Key exports include `_dl_map_cache`, `_dl_unmap_cache`, `_dl_protect_relro`, `_dl_load_shared_library`, `_dl_load_elf_shared_library`, `_dl_fixup`, `_dl_dprintf`, `_dl_strdup`, `and _dl_parse_dynamic_info. Uses struct elf_resolve`, `struct dyn_elf`, `ElfW(Ehdr)`, `ElfW(Phdr)`, `ElfW(Dyn)`, `dynamic_info`, `DL_LOADADDR_TYPE`, and architecture macros for mapping and relocation.

## Control Flow
Library search checks explicit paths, RPATH, `LD_LIBRARY_PATH`, RUNPATH, cache, multilib, interpreter path, and standard library paths depending on build options. ELF loading opens and validates the file, maps `PT_LOAD` segments, handles special segments, parses dynamic tags, makes text writable for `DT_TEXTREL`, creates the module record, records TLS metadata, appends symbol-chain entries, initializes PLTGOT, and performs DSBT table propagation when enabled. `_dl_fixup` recursively relocates dependencies, applies RELR and relative optimizations, then dispatches architecture relocation parsers for normal and PLT relocations.

## Dependencies
Depends on architecture sysdep macros, mmap/syscall wrappers, `_dl_add_elf_hash_table`, `_dl_parse_relocation_information`, `_dl_parse_lazy_relocation_information`, TLS helpers, cache format definitions, and debug infrastructure.

## Integration Points
This is the central integration point between object discovery, mapping, symbol-table registration, architecture relocation interpreters, TLS setup, and `dlopen`/startup dependency handling.

## Risks
Search order is security-sensitive, especially `$ORIGIN`, secure mode, and preload paths. TEXTREL remapping differs between MMU and no-MMU systems. DSBT index allocation can overflow or conflict. Recursive fixup order must keep dependencies relocated before users.

## Test/Build Signals
Tests should cover dependency search order, cache corruption handling, duplicate inode reuse, `RTLD_NOLOAD`, RELRO protection, TEXTREL DSOs, TLS program headers, lazy versus now binding, and DSBT configurations.
