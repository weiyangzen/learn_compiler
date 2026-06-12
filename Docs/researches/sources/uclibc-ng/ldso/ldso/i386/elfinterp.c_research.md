# Research: sources/uclibc-ng/ldso/ldso/i386/elfinterp.c

## Purpose
Implements i386 ELF relocation interpretation, lazy PLT resolution, copy relocations, and optional TLS relocations.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. Uses struct elf_resolve`, `struct r_scope_elem`, `struct symbol_ref`, `ELF_RELOC`, `ElfW(Sym)`, `and relocations R_386_32`, `PC32`, `GLOB_DAT`, `JMP_SLOT`, `RELATIVE`, `COPY`, and TLS variants.

## Control Flow
Lazy resolver indexes `DT_JMPREL`, resolves the symbol in global scope, patches the jump slot, and returns the address. Eager relocation resolves symbols, allows weak/TLS unresolved cases, patches absolute/PC-relative/GOT/copy/TLS records, and reports unsupported types to the parser. Lazy relocation adds module load address to unresolved `R_386_JMP_SLOT` entries.

## Dependencies
Depends on `_dl_find_hash`, `_dl_memcpy`, `CHECK_STATIC_TLS`, debug helpers, and i386 resolver assembly.

## Integration Points
Called by `_dl_fixup`; `resolve.S` calls `_dl_linux_resolver` for first-use PLT binding.

## Risks
Copy relocations depend on symbol size and source address correctness. TLS offsets differ between `TPOFF32` and `TPOFF`, making sign/offset mistakes likely if modified.

## Test/Build Signals
Runtime tests should cover lazy calls, copy relocations, `R_386_PC32`, and all enabled TLS relocation models.
