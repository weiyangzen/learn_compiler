# Research: sources/uclibc-ng/ldso/ldso/sh/elfinterp.c

## Purpose
Implements SuperH ELF interpreter relocation handling for the uClibc dynamic loader. It resolves lazy PLT entries, parses relocation records, applies SH relocation types, and exposes entry points used by the common loader to process lazy and non-lazy relocation tables.

## Important APIs/Data Structures
Key entry points are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. The code works with struct elf_resolve`, `struct r_scope_elem`, `ELF_RELOC`, `ElfW(Sym)`, `struct symbol_ref`, `dynamic tags such as DT_JMPREL`, `DT_SYMTAB`, `and DT_STRTAB`, `plus SH relocation constants including R_SH_DIR32`, `R_SH_GLOB_DAT`, `R_SH_JMP_SLOT`, `R_SH_RELATIVE`, `R_SH_COPY`, and TLS relocations when enabled.

## Control Flow
Lazy binding enters `_dl_linux_resolver`, derives the relocation from `DT_JMPREL`, resolves the symbol with `_dl_find_hash`, patches the GOT slot unless debug no-fixup mode is active, and returns the target address. Eager relocation uses `_dl_parse` to iterate relocation entries and dispatch each record to `_dl_do_reloc`; unsupported relocation types return a negative code that terminates the loader, while unresolved strong symbols return a recoverable positive code for dlopen callers.

## Dependencies
Depends on `ldso.h`, `loader globals such as _dl_loaded_modules`, `_dl_progname`, `debug flags`, `_dl_find_hash`, `_dl_dprintf`, `_dl_exit`, `_dl_memcpy`, `and TLS support macros. It also depends on SH ABI relocation semantics and addend-carrying ELF_RELOC` records.

## Integration Points
Included by the architecture-specific ldso build and by libdl through the `LDSO_ELFINTERP` macro. Its public resolver pairs with `sh/resolve.S`, and the parse functions are called by common loader relocation paths.

## Risks
Incorrect GOT patching breaks all lazy calls for the module. Weak/TLS symbol handling is subtle, and relocation addend math must match SH ABI expectations. Debug no-fixup mode changes side effects, so tests that only run with debug flags may miss production relocation writes.

## Test/Build Signals
Build signals are successful SH ldso/libdl compilation and relocation-type coverage. Runtime signals include lazy and eager binding of shared objects, copy relocation behavior, unresolved weak symbols, and TLS relocation tests when `USE_TLS` is enabled.
