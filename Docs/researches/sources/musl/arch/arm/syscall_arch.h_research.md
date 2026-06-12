# Research: sources/musl/arch/arm/syscall_arch.h

## Purpose
This 110-line musl header for the `arm` port, implements raw Linux system call inline helpers for 0 through 6 arguments using the architecture calling convention. It belongs to the musl architecture internals surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- `__syscall0`
- `__syscall1`
- `__syscall2`
- `__syscall3`
- `__syscall4`
- `__syscall5`
- `__syscall6`
- `__SYSCALL_LL_E(x)`
- `__SYSCALL_LL_O(x)`
- `__ASM____R7__`
- `__asm_syscall(...)`
- `R7_OPERAND`
- `SYSCALL_FADVISE_6_ARG`
- `SYSCALL_IPC_BROKEN_MODE`
- `VDSO_USEFUL`
- `VDSO_CGT32_SYM`
- `VDSO_CGT32_VER`
- `VDSO_CGT_SYM`
- `VDSO_CGT_VER`
- `VDSO_CGT_WORKAROUND`
- No named structs or typedefs are declared in this file.

Key extracted surface: inline functions: `__syscall0`, `__syscall1`, `__syscall2`, `__syscall3`, `__syscall4`, `__syscall5`, `__syscall6`; macros/constants: `__SYSCALL_LL_E(x)`, `__SYSCALL_LL_O(x)`, `__ASM____R7__`, `__asm_syscall(...)`, `R7_OPERAND`, `SYSCALL_FADVISE_6_ARG`, `SYSCALL_IPC_BROKEN_MODE`, `VDSO_USEFUL`, `VDSO_CGT32_SYM`, `VDSO_CGT32_VER`, `VDSO_CGT_SYM`, `VDSO_CGT_VER`, `VDSO_CGT_WORKAROUND`.

## Control Flow
Raw syscall wrappers bind syscall numbers and arguments to architecture-prescribed registers, execute the trap instruction, and return the kernel result directly to generic syscall/error-handling layers.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/arm` before `arch/generic`, so it overrides generic fallbacks with target ABI values. Contains inline assembly and therefore depends on compiler support for the target register names/instruction mnemonics.

## Integration Points
This file integrates with architecture-specific libc startup, syscall, threading, dynamic linker, or ABI code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. Inline assembly constraints are compiler- and register-allocation-sensitive; small edits can compile but fail at runtime on the target architecture. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: syscall smoke tests such as getpid/write/mmap must pass on the target or emulator.
