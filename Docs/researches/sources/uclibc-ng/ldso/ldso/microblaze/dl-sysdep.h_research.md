# Research: sources/uclibc-ng/ldso/ldso/microblaze/dl-sysdep.h

## Purpose
Defines MicroBlaze ELF machine settings, GOT initialization, relocation classification, and bootstrap address helpers.

## Important APIs and Data Structures
Defines `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `ARCH_NEEDS_BOOTSTRAP_RELOCS`, `and elf_machine_type_class. Inline helpers include elf_machine_dynamic`, `elf_machine_load_address`, `and elf_machine_relative`.

## Control Flow
`INIT_GOT` installs the module pointer and `_dl_linux_resolve` into GOT entries. The generic loader calls the inline helpers to find `_DYNAMIC`, compute load offset, and apply relative relocations.

## Dependencies
Depends on `<elf.h>`, MicroBlaze relocation constants, and `_dl_linux_resolver`.

## Integration Points
Supplies machine validation and relocation classification to the generic loader and MicroBlaze `elfinterp.c`.

## Risks
Wrong load-address computation offsets all relocations. Misclassification of `JUMP_SLOT`, TLS, or COPY relocations can change symbol lookup scope and undefined-symbol handling.

## Test and Build Signals
Build MicroBlaze ldso and run programs that use PLT calls, global data, relative relocations, and any supported TLS forms.
