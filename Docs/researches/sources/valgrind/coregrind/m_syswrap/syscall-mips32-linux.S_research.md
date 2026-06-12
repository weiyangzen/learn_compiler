# Research: sources/valgrind/coregrind/m_syswrap/syscall-mips32-linux.S

## Purpose
This file implements the MIPS32 Linux client syscall trampoline. It supports MIPS syscall result conventions, stack-passed syscall arguments, signal-mask switching, and interruption range export.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It reads guest registers `r2`/`v0`, `r4`-`r7`, guest stack arguments, and writes back `r2`, `r3`, and `r7` to preserve result/error state.

It exports `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` as `.long` label addresses.

## Control Flow
The function builds a stack frame, calls `rt_sigprocmask`, checks MIPS `a3`/`$7` for sigmask errors, loads syscall number and arguments from guest state, copies additional guest stack args, executes `syscall`, commits result registers, restores `postmask`, and returns zero. Failure returns `0x8000`.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_mips32_linux`. It depends on MIPS Linux `VKI_SIG_SETMASK == 3` and the convention that `$7` flags syscall error.

## Integration Points
Syswrap main uses the trampoline for client syscalls; MIPS `SysRes` constructors elsewhere use `v0`, `v1`, and `a3`-style error information. Interruption handling uses the exported label range table.

## Risks
The file contains TODO-like comments around sigmask error handling, suggesting known fragility. Stack argument copy offsets and MIPS delay-slot behavior are easy to break. Not committing all result/error registers would misrepresent MIPS dual-result behavior.

## Test/Build Signals
Build MIPS32 Linux and run tests for stack-argument syscalls, error-flag returns, interrupted syscalls, and big/little-endian configurations where applicable.
