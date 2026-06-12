# Research: sources/uclibc-ng/ldso/ldso/riscv32/elfinterp.c

## Purpose
Implements 32-bit RISC-V relocation processing and lazy PLT resolution.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, and RELA records.

## Control Flow
Lazy PLT calls resolve `DT_JMPREL entries with _dl_find_hash`, `patch the target address`, `and return it. Eager relocation handles R_RISCV_NONE`, `R_RISCV_32`, `R_RISCV_JUMP_SLOT`, `R_RISCV_RELATIVE`, `R_RISCV_COPY`, `and TLS relocations R_RISCV_TLS_DTPMOD32`, `R_RISCV_TLS_DTPREL32`, `and R_RISCV_TLS_TPREL32. Lazy relocation handles R_RISCV_JUMP_SLOT`.

## Dependencies
Depends on `ldso.h`, `RISC-V relocation constants`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, and TLS helpers when enabled.

## Integration Points
Called by generic relocation code and riscv32 `resolve.S`. Type classification is supplied by `riscv32/dl-sysdep.h`.

## Risks
TLS offset formulas depend on RISC-V ABI constants such as DTV/TP offsets. COPY relocations and unresolved weak symbols need careful symbol metadata handling.

## Test and Build Signals
Run riscv32 binaries with external calls, shared global data, COPY relocations, relative relocations, and TLS variables. Test lazy and eager binding modes.
