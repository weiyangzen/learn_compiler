# Research: sources/valgrind/coregrind/m_syswrap/syscall-arm64-freebsd.S

## Purpose
This file implements the ARM64 FreeBSD client syscall trampoline. It handles FreeBSD carry-flag error reporting, second return value commit, client signal-mask switching, and interruption range export.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It reads guest `X0` through `X7`, puts the syscall number in `x8`, writes `X0` and `X1` back to guest state, and stores carry status through `cflag`.

It exports the standard `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` addresses as `.quad` entries.

## Control Flow
The function saves register pairs on the stack, calls `sigprocmask` with `sysmask`, loads up to eight syscall arguments from guest state, executes `svc 0`, commits `x0`/`x1` and a carry-derived error byte, restores `postmask`, and returns zero. A sigmask error returns `0x8000 | error`.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is guarded by `VGP_arm64_freebsd`. It depends on `__NR_sigprocmask`, `VKI_SIG_SETMASK == 3`, and ARM64 condition-code handling for FreeBSD carry.

## Integration Points
FreeBSD wrapper code consumes the raw result, second result, and carry flag. Interruption fixup consumes the exported `blksys_*` labels.

## Risks
The code explicitly clears carry before the reblock sigmask syscall; altering condition-code behavior can corrupt saved syscall error status. The final preprocessor comment references `VGP_arm_freebsd`, which is only a comment but could confuse maintenance.

## Test/Build Signals
Build signals include ARM64 FreeBSD assembly success. Runtime tests should validate error carry, second return value, seven/eight argument calls, and interruption before and after result commit.
