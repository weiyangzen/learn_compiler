# Research: sources/uclibc-ng/ldso/ldso/mips/dl-sysdep.h

## Purpose
Defines MIPS-specific ELF relocation encoding, dynamic tags, GOT initialization, relocation classification, load-address helpers, and ABI-dependent pointer assembly macros.

## Important APIs and Data Structures
Defines MIPS64 relocation-info structures/unions, `ELF64_MIPS_R_* macros`, `ARCH_NUM`, `DT_MIPS_GOTSYM_IDX`, `DT_MIPS_LOCAL_GOTNO_IDX`, `DT_MIPS_SYMTABNO_IDX`, `DT_MIPS_PLTGOT_IDX`, `ARCH_DYNAMIC_INFO`, `ARCH_SKIP_RELOC`, `INIT_GOT`, `MAGIC1`, `MAGIC2`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `elf_machine_type_class`, `OFFSET_GP_GOT`, `and DL_MALLOC_ALIGN. Declares __dl_runtime_resolve`, `__dl_runtime_pltresolve`, `and _dl_perform_mips_global_got_relocations`.

## Control Flow
Dynamic parsing stores MIPS-specific tags. `INIT_GOT` seeds resolver entries, handles PLTGOT, and applies load displacement to local GOT entries. Inline helpers compute the GOT from `$gp`, dynamic address, load address, and relative relocation behavior.

## Dependencies
Depends on `<elf.h>`, `<link.h>`, `<sgidefs.h> via related startup/resolver code`, `MIPS ABI relocation constants`, `and runtime resolver functions from mips/resolve.S and mips/elfinterp.c`.

## Integration Points
Used by generic loader dynamic parsing, symbol lookup classification, GOT initialization, MIPS global GOT relocation, and architecture-specific relocation parsing.

## Risks
MIPS packs relocation type and symbol fields differently for 64-bit; errors corrupt relocation decoding. GOT local/global split and `$gp` offset assumptions are fragile. `ARCH_SKIP_RELOC` affects unresolved-symbol behavior for PLT symbols.

## Test and Build Signals
Build O32, N32, and N64 variants when available. Runtime tests should cover local GOT relocation, global GOT relocation, PLT calls, COPY relocations, and TLS relocations.
