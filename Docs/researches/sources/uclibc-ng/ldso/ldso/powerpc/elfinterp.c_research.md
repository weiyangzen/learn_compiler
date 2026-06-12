# Research: sources/uclibc-ng/ldso/ldso/powerpc/elfinterp.c

## Purpose
Implements PowerPC GOT/PLT initialization, lazy binding, and relocation processing.

## Important APIs and Data Structures
Key APIs are `_dl_init_got`, `_dl_linux_resolver`, `_dl_do_reloc`, `_dl_parse_lazy_relocation_information`, `_dl_parse`, `and _dl_parse_relocation_information. It uses PowerPC PLT words`, `struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, and RELA entries.

## Control Flow
`_dl_init_got builds initial PLT resolver code and data. _dl_linux_resolver resolves a PLT relocation`, `patches the PLT/GOT data`, `and returns the resolved address. _dl_do_reloc handles R_PPC_RELATIVE`, `R_PPC_ADDR32`, `R_PPC_GLOB_DAT`, `R_PPC_JMP_SLOT`, `R_PPC_COPY`, `16-bit high/low address forms`, `TLS forms R_PPC_DTPMOD32`, `R_PPC_DTPREL32`, `R_PPC_TPREL32`, `R_PPC_REL24`, `and R_PPC_NONE. _dl_parse` iterates relocation tables and invokes the relocation callback.

## Dependencies
Depends on `ldso.h`, `PowerPC relocation constants`, `opcode/cache macros from powerpc/dl-sysdep.h`, `_dl_find_hash`, `_dl_memcpy`, `_dl_exit`, and TLS helpers.

## Integration Points
Called by generic loader relocation stages and by `powerpc/resolve.S`. `_dl_init_got` is referenced by the PowerPC `INIT_GOT` macro.

## Risks
PowerPC PLT rewriting combines data relocation with executable instruction generation and cache synchronization. `R_PPC_REL24` range checks are critical for non-PIC shared objects. TLS offset constants must match ABI expectations.

## Test and Build Signals
Run PowerPC binaries with lazy and eager binding, shared global data, long PLT tables, COPY relocations, branch relocations, and TLS variables. Check for instruction-cache-related first-call failures.
