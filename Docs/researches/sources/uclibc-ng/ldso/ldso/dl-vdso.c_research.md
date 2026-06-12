# Research: sources/uclibc-ng/ldso/ldso/dl-vdso.c

## Purpose
Discovers kernel-provided vDSO functions from `AT_SYSINFO_EHDR` and stores callable pointers for time-related fast paths.

## Important APIs/Data Structures
Exports `load_vdso`, `_dl__vdso_gettimeofday`, `_dl__vdso_clock_gettime`, `optional _dl__vdso_clock_gettime64`, `and getter functions. Internal elf_infos` tracks the vDSO ELF header, section/string/symbol/version/dynamic tables, text section, and version strings.

## Control Flow
If vDSO support is disabled, `load_vdso only emits optional debug output. When enabled`, `it checks for a kernel vDSO and VDSO_DISABLE`, `validates the ELF header/class`, `scans section headers for .dynsym`, `.dynstr`, version, dynamic, and text sections, cross-checks dynamic table pointers, loads version strings, then scans function symbols and records known vDSO function addresses.

## Dependencies
Depends on `ldso.h`, `auxv startup data`, `generated configuration`, `ELF section/dynamic formats`, `_dl_getenv`, `_dl_memcmp`, `_dl_strcmp`, `_dl_dprintf`, and architecture-overridable vDSO symbol names.

## Integration Points
Called by `dl-startup.c` after `_dl_get_ready_to_run`. Architecture syscall headers read the populated function pointers through weak getters.

## Risks
The code relies on section headers being available in the vDSO and has a fixed `vers_strings[10]` array. It uses ELF64 symbol-type macro even under generic `ELF_BITS`, which is worth auditing.

## Test/Build Signals
Runtime tests should cover no vDSO, `VDSO_DISABLE`, valid vDSO discovery, time64 symbol discovery, and debug output. Build should cover `__VDSO_SUPPORT__` enabled/disabled and 32/64-bit configurations.
