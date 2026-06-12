# Research: sources/musl/arch/generic/bits/link.h

## Purpose
This 1-line musl header provides generic fallback definitions for musl architectures that do not override this bits/header contract; it defines architecture link-map or register-save structures used by the dynamic linker and dl_iterate_phdr surfaces. It belongs to the dynamic-linker introspection surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- No macros or constants are declared in this file.
- `Elf_Symndx`

Key extracted surface: typedefs: `Elf_Symndx`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Used as the fallback include directory after the active architecture directory when no target-specific header exists.

## Integration Points
This file integrates with dl_iterate_phdr, r_debug, and debugger rendezvous data. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
