# Research: sources/uclibc-ng/ldso/ldso/sparc/elfinterp.c

## Purpose
Implements SPARC ELF relocation and lazy PLT fixup for the dynamic loader. It contains SPARC instruction encodings used to rewrite PLT entries and applies SPARC RELA relocation records for normal, copy, PLT, relative, branch, and TLS relocations.

## Important APIs/Data Structures
Important entry points are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. The file uses ELF_RELOC`, `ElfW(Sym)`, `struct elf_resolve`, `struct r_scope_elem`, `struct symbol_ref`, `SPARC opcode constants such as OPCODE_SETHI_G1 and OPCODE_JMP_G1`, `and relocation constants such as R_SPARC_JMP_SLOT`, `R_SPARC_RELATIVE`, `R_SPARC_COPY`, `R_SPARC_WDISP30`, and TLS forms.

## Control Flow
Lazy binding receives a PLT-derived relocation value, converts it to an offset into `.rela.plt`, resolves the symbol, and patches the PLT instruction words to branch to the resolved address. Non-lazy processing iterates relocation records through `_dl_parse`, performs symbol lookup as needed, applies addends, and then writes either data words or instruction fields according to the relocation type.

## Dependencies
Depends on loader services from `ldso.h`, `dynamic-section entries`, `_dl_find_hash`, `debug lookup/printing helpers`, `and SPARC ABI instruction layouts. It also depends on the assembly resolver in sparc/resolve.S` to pass the expected link-map and PLT context.

## Integration Points
Used by the SPARC ldso build and included in libdl through the selected `LDSO_ELFINTERP`. It cooperates with `sparc/dl-sysdep.h` for GOT initialization, type classification, and relative relocation handling.

## Risks
Self-modifying PLT instruction writes are architecture-sensitive and can fail if offsets, instruction fields, or cache assumptions change. The conversion from PLT return value to relocation index is especially brittle. Copy relocations and weak undefined symbols require careful compatibility behavior.

## Test/Build Signals
SPARC cross-builds should assemble the resolver and compile this C file without relocation enum gaps. Runtime signals are lazy binding, eager relocation, branch relocations, copy relocations, and TLS relocation behavior on SPARC binaries.
