# Research: sources/valgrind/coregrind/m_syswrap/syscall-amd64-linux.S

## Purpose
This assembly file implements the amd64 Linux client syscall trampoline. It performs a client syscall while temporarily applying the client's signal mask, commits the syscall result to guest state, and exports label ranges for precise signal/syscall fixup.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It reads `VexGuestAMD64State` fields via `OFFSET_amd64_RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9`, and writes `OFFSET_amd64_RAX`.

The exported `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` identify the syscall lifecycle ranges.

## Control Flow
The function saves callee-saved registers, uses `rt_sigprocmask` to switch to `sysmask`, loads syscall arguments from guest state, executes the Linux `syscall` instruction, stores `%rax` into guest state, restores `postmask`, and returns zero. If either sigmask syscall returns a negative error, it returns `0x8000 | errno`.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is compiled for `VGP_amd64_linux`. It depends on Linux `__NR_rt_sigprocmask`, `VKI_SIG_SETMASK == 2`, and amd64 syscall convention with argument four in `%r10`.

## Integration Points
Syswrap main uses this routine to execute guest syscalls instead of Valgrind-owned syscalls. Signal-delivery code uses the exported label addresses to decide whether to restart, complete, or leave a syscall committed.

## Risks
The function intentionally saves and restores call arguments around sigmask syscalls; missing a register would corrupt guest syscall execution. The code writes only `%rax`, matching Linux's single-result convention; using it for an ABI with secondary result state would be wrong.

## Test/Build Signals
Signals include amd64 Linux assembly success, syscall argument smoke tests, error return tests for `-errno`, blocking syscall interruption/restart tests, and tool-visible behavior under signal delivery during a syscall.
