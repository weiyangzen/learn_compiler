# Research: sources/valgrind/coregrind/m_syswrap/syscall-amd64-freebsd.S

## Purpose
This file implements the amd64 FreeBSD client syscall trampoline. It temporarily installs the client's syscall signal mask, performs the client syscall using guest register and stack arguments, commits result registers, and exposes interruption ranges.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It uses `VexGuestAMD64State` offsets for `%rdi`, `%rsi`, `%rdx`, `%r10`, `%r8`, `%r9`, `%rsp`, `%rax`, and `%rdx`. It writes the syscall carry flag to the caller-provided `cflag` pointer.

Exports `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` map to labels `1` through `5`.

## Control Flow
The function saves incoming parameters, calls `sigprocmask(SIG_SETMASK, sysmask, postmask)`, loads six register arguments and two stack arguments from the guest state, pushes a fake return address, executes `syscall`, stores `%rax` and `%rdx` back to guest state, records carry with `setc`, restores `postmask`, and returns zero. Sigmask failures branch to a return value with bit `0x8000` set.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is guarded by `VGP_amd64_freebsd`. It depends on `__NR_sigprocmask` and `VKI_SIG_SETMASK == 3`.

## Integration Points
FreeBSD syswrap main logic uses the entry point to execute client syscalls and the exported label ranges to fix guest state after signal interruption. `m_syscall.c` separately uses FreeBSD carry/second-result conventions for Valgrind-owned syscalls.

## Risks
FreeBSD uses carry to signal errors and `%rdx` for a second result, so failing to preserve either changes client-visible results. Stack offsets for `a7`, `cflag`, and guest stack arguments are ABI-sensitive.

## Test/Build Signals
Useful signals are amd64 FreeBSD assembly/build success, syscall error tests that validate carry propagation, dual-result syscall tests, and signal interruption tests across setup/restart/complete/committed ranges.
