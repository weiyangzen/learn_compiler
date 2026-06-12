# Research: sources/uclibc-ng/ldso/ldso/x86_64/dl-sysdep.h

## Purpose
Defines x86_64 machine-dependent ldso hooks for GOT initialization, ELF identification, relocation type classification, dynamic/load address discovery, and optimized relative relocation.

## Important APIs/Data Structures
Key definitions are `ELF_USES_RELOCA`, `INIT_GOT`, `MAGIC1`, `ELF_TARGET`, `elf_machine_type_class`, `elf_machine_load_address`, `elf_machine_dynamic`, `and elf_machine_relative. It references _dl_linux_resolve`, `__ehdr_start`, `and _DYNAMIC`.

## Control Flow
GOT initialization stores the resolver address and module pointer for PLT lazy binding. Bootstrap/common code reads the load address and dynamic address through inline helpers, and `elf_machine_relative` walks a count of RELA records writing `load_off + r_addend` to each target.

## Dependencies
Depends on `<elf.h>`, `<link.h>`, x86_64 relocation constants, the resolver trampoline, and ELF symbols emitted by the linker.

## Integration Points
Consumed by common ldso code for x86_64 and paired with `x86_64/resolve.S`, `x86_64/dl-startup.h`, `and x86_64/elfinterp.c`.

## Risks
The type classifier decides symbol-lookup policy for PLT, TLS, and copy relocations; mistakes can alter weak/copy semantics. `elf_machine_relative` assumes a nonzero count and contiguous RELA records.

## Test/Build Signals
x86_64 ldso builds and dynamic executable startup are baseline signals. Tests should cover lazy PLT resolution, relative relocations, copy relocations, and TLS relocation classes.
