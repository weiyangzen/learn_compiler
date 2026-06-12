# Research: sources/uclibc-ng/libc/misc/internals/reloc_static_pie.c

## Purpose
`reloc_static_pie.c` performs early self-relocation for static PIE startup before the normal runtime is available.

## Important APIs/Data Structures
- `void reloc_static_pie(ElfW(Addr) load_addr)` is the entry point.
- `struct elf_resolve tpnt_tmp` is a temporary dynamic-linker object used to parse relocation metadata.
- Macros include `DL_BOOT_COMPUTE_GOT`, `DL_BOOT_COMPUTE_DYN`, `__dl_parse_dynamic_info`, `DL_RELOCATE_RELR`, `elf_machine_relative`, `and optional PERFORM_BOOTSTRAP_RELOC`.
- `INDX_MAX` determines whether ordinary and PLT relocation tables are walked separately.
- Native-thread builds update `_dl_load_base`.

## Control Flow
The function computes GOT and dynamic-section addresses from the load address, zeroes a temporary resolver structure, parses dynamic information, performs architecture bootstrap GOT adjustments if required, applies RELR relocations when supported, walks relocation table slots for regular and jump relocations, handles packed relative relocation counts first, and optionally applies architecture-specific bootstrap relocations for remaining entries. It finishes by recording the load base for native-thread builds.

## Dependencies
- ELF and dynamic-loader headers: `<link.h>`, `<elf.h>`, `<dl-elf.h>`, `and <ldso.h>`.
- Architecture startup headers for m68k, mips, and xtensa.
- Architecture macros for relocation address calculation and relocation execution.
- Build flag `-DL_rcrt1` and stack-protector disablement from the internals makefile.

## Integration Points
- Runs in static PIE startup before ordinary libc initialization.
- Bridges the static executable image to dynamic-loader relocation helpers without a full loader object.
- Provides load-base state used by TLS/native-thread code after relocation.

## Risks
- This code executes before many libc services are safe; it uses loader primitives such as `_dl_memset` instead of ordinary assumptions.
- Architecture macro correctness is essential; relocation mistakes crash before diagnostics are available.
- Relative relocation count handling must keep `rel_addr` and `rel_size` aligned with table formats.
- FDPIC and RELR gates must match target ABI.
- Stack protector must stay disabled because canary setup happens later.

## Test/Build Signals
- Static PIE builds should compile `reloc_static_pie.o` with `-DL_rcrt1`.
- Runtime smoke tests should run static PIE binaries on each supported architecture and confirm constructors and TLS work after relocation.
- Relocation tests should include relative relocations, PLT relocations, RELR-enabled binaries, and architectures requiring bootstrap relocations.
