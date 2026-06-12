# Research: sources/valgrind/coregrind/m_coredump/coredump-macho.c

## Purpose
This file is the Darwin-specific coredump implementation placeholder. It declares the coredump entry point for Mach-O platforms but does not currently generate a core file.

## Important APIs and Data Structures
- The only function is `VG_(make_coredump)(ThreadId tid, const vki_siginfo_t *si, ULong max_size)`.
- It takes the same public coredump signature as the ELF and Solaris implementations.
- No local data structures are defined.

## Control Flow
- The entire file is compiled only under `VGO_darwin`.
- `VG_(make_coredump)` immediately returns; its body contains only a FIXME-style comment.

## Dependencies
- Includes core basics, VKI signal types, the public coredump declaration, and thread-state definitions.
- It has no Mach-specific implementation dependencies despite being the Mach-O target file.

## Integration Points
- Satisfies the platform-specific `VG_(make_coredump)` symbol expected by crash-handling code on Darwin builds.
- Maintains API parity with `coredump-elf.c` and `coredump-solaris.c`.

## Risks
- Darwin users do not receive Valgrind-generated core files through this path.
- Callers may believe coredump generation succeeded because the stub has no failure report.
- Any future implementation must map Valgrind `ThreadState` and client mappings into Mach-O core conventions.

## Test and Build Signals
- Darwin builds should link with this stub.
- Runtime tests on Darwin should expect no core file from this implementation.
- A future implementation would need tests for Mach thread states, mapped segments, naming, and debugger compatibility.
