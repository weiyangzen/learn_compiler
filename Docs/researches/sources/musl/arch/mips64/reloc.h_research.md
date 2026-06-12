# Research: sources/musl/arch/mips64/reloc.h

## Purpose
This 61-line musl header for the `mips64` port, maps ELF relocation numbers and dynamic-linker relocation helper rules for this architecture. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `ISA_SUFFIX`
- `ENDIAN_SUFFIX`
- `FP_SUFFIX`
- `LDSO_ARCH`
- `TPOFF_K`
- `REL_SYM_OR_REL`
- `REL_PLT`
- `REL_COPY`
- `REL_DTPMOD`
- `REL_DTPOFF`
- `REL_TPOFF`
- `R_TYPE(x)`
- `R_SYM(x)`
- `R_INFO(s,t)`
- `NEED_MIPS_GOT_RELOCS`
- `DT_DEBUG_INDIRECT`
- `DT_DEBUG_INDIRECT_REL`
- `ARCH_SYM_REJECT_UND(s)`
- `... 2 more entries`
- No named structs or typedefs are declared in this file.

Key extracted surface: macros/constants: `ISA_SUFFIX`, `ENDIAN_SUFFIX`, `FP_SUFFIX`, `LDSO_ARCH`, `TPOFF_K`, `REL_SYM_OR_REL`, `REL_PLT`, `REL_COPY`, `REL_DTPMOD`, `REL_DTPOFF`, `REL_TPOFF`, `R_TYPE(x)`, `R_SYM(x)`, `R_INFO(s,t)`, `... 6 more entries`.

## Control Flow
The dynamic linker includes these relocation constants and helper macros while scanning ELF relocation records, dispatching each relocation kind to generic or target-specific relocation logic.

## Dependencies
Includes `<endian.h>`. Selected by the musl Makefile/include path through `-I$(srcdir)/arch/mips64` before `arch/generic`, so it overrides generic fallbacks with target ABI values. Contains inline assembly and therefore depends on compiler support for the target register names/instruction mnemonics.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. Inline assembly constraints are compiler- and register-allocation-sensitive; small edits can compile but fail at runtime on the target architecture. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: dynamic-linker relocation tests and shared-library loading must succeed for the target ABI.
