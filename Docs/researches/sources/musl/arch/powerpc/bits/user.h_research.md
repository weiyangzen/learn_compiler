# Research: sources/musl/arch/powerpc/bits/user.h

## Purpose
This 23-line musl header for the `powerpc` port, declares ptrace/core-dump user register structures used by debuggers and kernel-facing interfaces. It belongs to the debugging/core-file interfaces surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `ELF_NGREG`
- `ELF_NFPREG`
- `ELF_NVRREG`
- `user`
- `elf_gregset_t`
- `elf_fpregset_t`
- `u`

Key extracted surface: macros/constants: `ELF_NGREG`, `ELF_NFPREG`, `ELF_NVRREG`; structures/unions: `user`; typedefs: `elf_gregset_t`, `elf_fpregset_t`, `u`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/powerpc` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with ptrace users, core dump consumers, and register inspectors. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
