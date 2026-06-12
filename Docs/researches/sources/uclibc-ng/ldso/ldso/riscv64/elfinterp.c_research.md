# Research: sources/uclibc-ng/ldso/ldso/riscv64/elfinterp.c

## Purpose
Implements 64-bit RISC-V relocation processing and lazy PLT resolution.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, and RELA records.

## Control Flow
Lazy PLT calls resolve `DT_JMPREL entries and patch target slots. Eager relocation handles R_RISCV_NONE`, `R_RISCV_64`, `R_RISCV_JUMP_SLOT`, `R_RISCV_RELATIVE`, `R_RISCV_COPY`, `and TLS relocations R_RISCV_TLS_DTPMOD64`, `R_RISCV_TLS_DTPREL64`, `and R_RISCV_TLS_TPREL64. Lazy relocation handles R_RISCV_JUMP_SLOT`.

## Dependencies
Depends on `ldso.h`, `RISC-V relocation constants`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, and TLS helpers when enabled.

## Integration Points
Called by generic relocation phases and riscv64 `resolve.S`. Relocation class decisions come from `riscv64/dl-sysdep.h`.

## Risks
64-bit TLS and relocation writes must preserve full pointer width. COPY relocations require valid resolved symbol size and address.

## Test and Build Signals
Run riscv64 binaries with external calls, shared global data, COPY relocations, relative relocations, and TLS variables in lazy and eager binding modes.
