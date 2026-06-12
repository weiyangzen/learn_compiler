# Research: sources/valgrind/coregrind/m_syswrap/syscall-arm-linux.S

## Purpose
This file implements the ARM Linux client syscall trampoline. It runs client syscalls with the correct per-thread signal mask and exports instruction ranges for interrupted syscall recovery.

## Important APIs/Data Structures
The exported API is `ML_(do_syscall_for_client_WRK)`. It reads guest ARM registers `R0` through `R5` using `OFFSET_arm_*`, puts the syscall number in `r7`, and writes the syscall result back to guest `R0`.

`ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` expose label addresses in `.rodata`.

## Control Flow
The function saves incoming parameters and callee-sensitive registers, invokes `rt_sigprocmask(SIG_SETMASK, sysmask, postmask)`, loads syscall arguments from guest state, executes `svc 0`, commits `r0`, restores `postmask`, and returns zero. Sigmask failure returns a nonzero value with `0x8000` set.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is compiled only for `VGP_arm_linux`. It depends on Linux ARM syscall convention with syscall number in `r7` and `VKI_SIG_SETMASK == 2`.

## Integration Points
The trampoline is called by core syscall wrapping to execute guest syscalls. Signal fixup code uses the exported lifecycle labels to emulate kernel restart/commit behavior.

## Risks
ARM uses negative return values for syscall errors, but this trampoline only commits raw `r0`; later normalization must interpret it correctly. Stack indexing for `nsigwords` and saved arguments is sensitive to the push layout.

## Test/Build Signals
Build ARM Linux assembly and run tests for six-argument syscalls, failed syscalls, signal interruption of blocking syscalls, and correct guest `R0` commit.
