# Research: sources/uclibc-ng/libc/sysdeps/linux/frv/bits/elf-fdpic.h

## Purpose
Defines frv-specific private libc header content for `elf-fdpic.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 115 lines / 4099 bytes and belongs to the FR-V Linux/uClibc-ng architecture port with FDPIC support hooks subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `elf32_fdpic_loadseg`, `elf32_fdpic_loadmap`, `elf32_fdpic_loadaddr`.
- Important macros/constants: `_BITS_ELF_FDPIC_H = /* These data structures are described in the FDPIC ABI extension.`, `__RELOC_POINTER(ptr`, `loadaddr) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<elf.h>`.
- Depends on the frv Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.
- Also integrates with FR-V FDPIC dynamic-loader relocation and program-header iteration support.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng frv sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
