# Research: sources/valgrind/coregrind/m_syswrap/syscall-amd64-solaris.S

## Purpose
This file implements amd64 Solaris client syscall trampolines, including a normal syscall path and a special `door_return` path. Both paths manage client signal masks and export interruption ranges.

## Important APIs/Data Structures
Exports include `ML_(do_syscall_for_client_WRK)` and `ML_(do_syscall_for_client_dret_WRK)`. Macros `ESTABLISH_STACKFRAME`, `UNBLOCK_SIGNALS`, `REBLOCK_SIGNALS`, and `SIMPLE_RETURN` define reusable frame and signal-mask handling.

The code reads/writes `VexGuestAMD64State` offsets, stores `%rax`, `%rdx`, and carry flag status, and in the door-return path also commits guest `%rsp` and `%rbp`. It exports `ML_(blksys_setup)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, `ML_(blksys_finished)`, and DRET-specific equivalents.

## Control Flow
The normal path installs `sysmask`, loads six register and two stack syscall arguments, executes `syscall`, commits `%rax`/`%rdx` plus carry, restores `postmask`, and returns. The DRET path switches to the client stack before syscall because Solaris stores door-return data on that stack, then commits stack/base pointer changes before returning to the Valgrind stack.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is guarded by `VGP_amd64_solaris`. It depends on Solaris `__NR_sigprocmask`, `VKI_SIG_SETMASK == 3`, and Solaris carry-flag syscall errors.

## Integration Points
Solaris syswrap logic chooses the normal or DRET trampoline and uses exported ranges for interrupted syscall fixup. The DRET path integrates with Solaris door IPC semantics where the kernel mutates the client stack.

## Risks
Carry flag preservation is explicitly fragile: code between syscall completion and `setc` must not alter flags. `door_return` changes `%rsp` and `%rbp`, so any frame-addressing mistake can strand execution on the wrong stack.

## Test/Build Signals
Build signals include amd64 Solaris assembly success. Runtime signals include normal syscall success/error, interrupted syscall delivery, door-return behavior, and tests verifying `%rdx`, carry, `%rsp`, and `%rbp` guest commits.
