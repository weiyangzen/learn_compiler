# Research: sources/valgrind/coregrind/m_syswrap/syscall-s390x-linux.S

## Purpose
This file implements the s390x Linux low-level syscall trampoline for Valgrind. Its job is to execute client syscalls with the client's signal mask installed, while exposing precise program-counter ranges for signal interruption fixup.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`, taking the syscall number in `r2`, guest state in `r3`, syscall mask in `r4`, post mask in `r5`, and signal word count in `r6`. It reads client arguments from `OFFSET_s390x_r2` through `OFFSET_s390x_r7` and writes the result back to guest `r2`. Stack save offsets `SP_R2` through `SP_R9` define where incoming arguments and clobbered registers are preserved. Exported `ML_(blksys_setup)`, `ML_(blksys_restart)`, `ML_(blksys_complete)`, `ML_(blksys_committed)`, and `ML_(blksys_finished)` hold label addresses for interruption classification.

## Control Flow
The helper starts at label `1`, saves `r2`-`r9`, and calls `rt_sigprocmask(SIG_SETMASK, sysmask, postmask, nsigwords)` with `svc __NR_rt_sigprocmask`. If this fails, it jumps to label `7`. On success, it loads the guest state into `r9`, loads guest syscall arguments into real `r2`-`r7`, places the syscall number in `r1`, and executes `svc 0` at label `2`. Label `3` stores the result from `r2` back into guest `r2`. Label `4` restores the post-syscall signal mask. Label `5` returns zero after restoring clobbered registers, and label `7` returns `0x8000 | error` after masking the error code.

## Dependencies
The file depends on Valgrind assembly macros from `pub_core_basics_asm.h`, syscall numbers from `pub_core_vkiscnums_asm.h`, and VEX guest register offsets from `libvex_guest_offsets.h`. It is guarded by `VGA_s390x`, so it is architecture-specific rather than OS macro-specific in this file.

## Integration Points
The trampoline is called by the core syscall wrapper machinery after PRE wrappers determine the syscall should reach the kernel. The exported `blksys_*` addresses are used by signal handling logic to repair guest state if a signal interrupts execution around `svc 0` or either signal-mask syscall.

## Risks
Correctness depends on `r1` holding the syscall number because s390x can encode syscall numbers in the `svc` instruction itself, and this trampoline instead uses `svc 0`. The comments and range labels are part of the ABI with the signal fixup logic; inserting instructions in the wrong interval can cause duplicate syscalls, missed commits, or bad restart state. Only guest `r2` is committed as the syscall result, so any multi-register return convention would require separate support.

## Test/Build Signals
Build coverage should include assembling this file for s390x and verifying the `.rodata` `blksys_*` symbols are present and 8-byte aligned. Runtime signals include interrupted blocking syscall tests, tests that exercise syscall failure and success return paths, and signal-mask restoration checks after syscalls complete.
