# Research: sources/uclibc-ng/ldso/ldso/xtensa/elfinterp.c

## Purpose
Implements Xtensa ELF relocation and lazy binding for the dynamic loader, with conditional support for FDPIC and TLS descriptors. It applies Xtensa relocation types, handles architecture-specific GOT/literal fixups, and provides relocation parser entry points to common ldso code.

## Important APIs/Data Structures
Important functions are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. The file uses struct elf_resolve`, `struct r_scope_elem`, `ELF_RELOC`, `ElfW(Sym)`, `struct symbol_ref`, `DL_RELOC_ADDR`, `Xtensa relocation constants such as R_XTENSA_GLOB_DAT`, `R_XTENSA_JMP_SLOT`, `R_XTENSA_SYM32`, `R_XTENSA_RTLD`, `R_XTENSA_RELATIVE`, and TLS descriptor constants when TLS is enabled.

## Control Flow
For non-FDPIC lazy binding, `_dl_linux_resolver` locates the PLT relocation, resolves the symbol, writes the GOT/literal slot, and returns the target. FDPIC builds stub the lazy resolver to return zero in this file. Eager relocation iterates with `_dl_parse`, handles local symbols without global lookup, applies relocation-specific writes, and routes failures back to the caller or exits on unsupported types.

## Dependencies
Depends on `ldso.h`, optional `dl-tls.h` and `tlsdeschtab.h`, loader lookup/debug helpers, Xtensa FDPIC macros, and dynamic tags recorded by `xtensa/dl-sysdep.h`. It also depends on `xtensa/resolve.S` for ABI-specific trampoline setup.

## Integration Points
Selected for Xtensa ldso/libdl builds. It integrates with Xtensa startup/GOT code, FDPIC load-address abstractions, and TLS descriptor assembly support in `dl-tlsdesc.S`.

## Risks
Xtensa has multiple ABI modes and optional FDPIC, so code paths can diverge sharply by configuration. Local symbol handling, `R_XTENSA_RTLD` addend interpretation, and TLS descriptor relocations are high-risk because they mix loader metadata with target ABI state.

## Test/Build Signals
Build both call0/windowed and FDPIC/non-FDPIC configurations where available. Runtime signals include lazy binding, eager relocation, local-symbol relocation, RTLD GOT metadata relocation, relative relocation, and TLS descriptor access.
