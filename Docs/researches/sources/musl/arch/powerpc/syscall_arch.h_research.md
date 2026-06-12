# Research: sources/musl/arch/powerpc/syscall_arch.h

## Purpose
This powerpc header defines the raw Linux syscall calling convention used by musl on this architecture. It provides inline `__syscall0` through higher-arity variants, argument packing macros, and any architecture-specific syscall/VDSO constants visible in the file.

## Important APIs/Data Structures
- Macros/constants: `__SYSCALL_LL_E`, `__SYSCALL_LL_O`, `SYSCALL_FADVISE_6_ARG`, `SO_RCVTIMEO_OLD`, `SO_SNDTIMEO_OLD`, `VDSO_USEFUL`, `VDSO_CGT32_SYM`, `VDSO_CGT32_VER`, `VDSO_CGT_SYM`, `VDSO_CGT_VER`.
- Functions or prototypes: `__syscall0`, `__asm__`, `__syscall1`, `__syscall2`, `__syscall3`, `__syscall4`, `__syscall5`, `__syscall6`.
- Assembly symbol aliases: `r0`, `r3`, `r4`, `r5`, `r6`, `r7`, `r8`.

## Control Flow
- Each inline syscall helper places the syscall number and arguments into architecture-prescribed registers, executes the trap instruction, then returns the raw kernel result.
- Higher-arity variants extend the same pattern with additional register constraints; generic musl wrappers perform errno normalization outside this file.
- Optional VDSO macros advertise faster clock/getcpu entry points for generic VDSO dispatch when present.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the powerpc compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `powerpc` builds; generic libc code includes this path through arch-specific include search order.
- Raw syscall wrappers in generic code rely on the `__syscallN` names and `__SYSCALL_LL_*` argument split macros defined here.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Inline assembly constraints are fragile across compiler versions and optimization levels; clobber lists and memory barriers must stay exact.

## Additional Notes
- The local scan found 10 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `__syscall0`, `__asm__`, `__syscall1`, `__syscall2`, `__syscall3`, `__syscall4`, `__syscall5`, `__syscall6`, which are the main review anchors.
- Assembly-facing tokens include `r0`, `r3`, `r4`, `r5`, `r6`, `r7`, `r8`, `static`, `register`, `return`.

## Test/Build Signals
- Build signal: compile musl for `powerpc` and ensure headers assemble under the supported compiler modes.
- Runtime signal: syscall smoke tests for argument counts, 64-bit argument splitting, errno paths, and VDSO clock fallbacks exercise this file.
