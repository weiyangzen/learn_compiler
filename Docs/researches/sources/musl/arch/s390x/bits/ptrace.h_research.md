# Research: sources/musl/arch/s390x/bits/ptrace.h

## Purpose
This s390x bits header contributes architecture-specific definitions for `ptrace` to musl public headers. Its purpose is to pin constants, register layouts, structure sizes, or feature masks to the Linux ABI for s390x.

## Important APIs/Data Structures
- Macros/constants: `PTRACE_SINGLEBLOCK`, `PTRACE_OLDSETOPTIONS`, `PTRACE_SYSEMU`, `PTRACE_SYSEMU_SINGLESTEP`, `PTRACE_PEEKUSR_AREA`, `PTRACE_POKEUSR_AREA`, `PTRACE_GET_LAST_BREAK`, `PTRACE_ENABLE_TE`, `PTRACE_DISABLE_TE`, `PTRACE_TE_ABORT_RAND`, `PT_STEPBLOCK`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the s390x compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `s390x` builds; generic libc code includes this path through arch-specific include search order.
- Public headers include this bits file to expose ABI-correct constants without duplicating per-arch definitions in generic headers.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- The local scan found 11 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.

## Test/Build Signals
- Build signal: compile musl for `s390x` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
