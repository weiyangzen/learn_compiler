# Research: sources/musl/arch/s390x/syscall_arch.h

## Purpose
This s390x header defines the raw Linux syscall calling convention used by musl on this architecture. It provides inline `__syscall0` through higher-arity variants, argument packing macros, and any architecture-specific syscall/VDSO constants visible in the file.

## Important APIs/Data Structures
- Macros/constants: `__SYSCALL_LL_E`, `__SYSCALL_LL_O`, `__asm_syscall`, `VDSO_USEFUL`, `VDSO_CGT_SYM`, `VDSO_CGT_VER`.
- Functions or prototypes: `__volatile__`, `__syscall0`, `__asm__`, `__asm_syscall`, `__syscall1`, `__syscall2`, `__syscall3`, `__syscall4`, `__syscall5`, `__syscall6`.
- Assembly symbol aliases: `r1`, `r2`, `r3`, `r4`, `r5`, `r6`, `r7`.

## Control Flow
- Each inline syscall helper places the syscall number and arguments into architecture-prescribed registers, executes the trap instruction, then returns the raw kernel result.
- Higher-arity variants extend the same pattern with additional register constraints; generic musl wrappers perform errno normalization outside this file.
- Optional VDSO macros advertise faster clock/getcpu entry points for generic VDSO dispatch when present.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the s390x compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `s390x` builds; generic libc code includes this path through arch-specific include search order.
- Raw syscall wrappers in generic code rely on the `__syscallN` names and `__SYSCALL_LL_*` argument split macros defined here.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Inline assembly constraints are fragile across compiler versions and optimization levels; clobber lists and memory barriers must stay exact.

## Additional Notes
- The local scan found 6 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `__volatile__`, `__syscall0`, `__asm__`, `__asm_syscall`, `__syscall1`, `__syscall2`, `__syscall3`, `__syscall4`; plus 2 more., which are the main review anchors.
- Assembly-facing tokens include `r1`, `r2`, `r3`, `r4`, `r5`, `r6`, `r7`, `return`, `static`, `register`; plus 1 more..

## Test/Build Signals
- Build signal: compile musl for `s390x` and ensure headers assemble under the supported compiler modes.
- Runtime signal: syscall smoke tests for argument counts, 64-bit argument splitting, errno paths, and VDSO clock fallbacks exercise this file.
