# Research: sources/uclibc-ng/ldso/ldso/powerpc/dl-sysdep.h

## Purpose
Defines PowerPC ELF machine settings, PLT encoding constants, cache synchronization helpers, GOT initialization, relocation classification, dynamic tags, and address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `PLT layout constants`, `many OPCODE_* encoders`, `PPC_DCBST`, `PPC_SYNC`, `PPC_ISYNC`, `PPC_ICBI`, `PPC_DIE`, `MAGIC1`, `ELF_TARGET`, `elf_machine_type_class`, `ELF_MACHINE_PLTREL_OVERLAP`, `ARCH_NUM`, `DT_PPC_GOT_IDX`, `and ARCH_DYNAMIC_INFO. Declares _dl_linux_resolver and _dl_init_got`.

## Control Flow
`INIT_GOT` delegates to `_dl_init_got`, which builds resolver PLT entries. Loader code uses cache flush/invalidate helpers after writing executable PLT instructions. Dynamic parsing records PowerPC GOT metadata.

## Dependencies
Depends on `<elf.h>`, PowerPC relocation constants, instruction encoding rules, cache-management assembly, and `_dl_init_got` in `powerpc/elfinterp.c`.

## Integration Points
Supplies the generic loader with PowerPC machine validation, relocation classification, PLT/GOT dynamic info, and relative relocation helpers.

## Risks
Generated PLT instruction words and cache synchronization must be exact. Missing instruction-cache invalidation can leave stale PLT code. Relocation overlap rules affect generic relocation ordering.

## Test and Build Signals
Build PowerPC ldso and run binaries that trigger lazy PLT creation, relative relocations, COPY relocations, and TLS relocations. First-call binding should execute freshly written PLT code.
