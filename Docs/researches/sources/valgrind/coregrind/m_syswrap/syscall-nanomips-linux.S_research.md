# Research: sources/valgrind/coregrind/m_syswrap/syscall-nanomips-linux.S

## Purpose
This file implements the nanoMIPS Linux client syscall trampoline. It adapts the common Valgrind syscall masking/restart protocol to nanoMIPS instructions and register naming.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It uses `save`/`restore`-style stack management, loads guest MIPS32-style registers for arguments, executes `syscall[32]`, and writes guest `r4`/`a0` as the result.

It exports standard `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` symbols as `.long` addresses.

## Control Flow
The function saves syscall parameters, sets `rt_sigprocmask`, checks for error in `a0`, loads syscall number and up to eight arguments from guest state, executes `syscall[32]`, commits `a0`, restores `postmask`, and returns zero or `0x8000` on sigmask failure.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_nanomips_linux`. It depends on nanoMIPS assembler syntax, `__NR_rt_sigprocmask`, and `VKI_SIG_SETMASK == 2`.

## Integration Points
Syswrap main calls this trampoline for nanoMIPS guest syscalls. `m_syscall.c` includes nanoMIPS-specific `SysRes` construction where Linux errors are represented differently from ordinary MIPS paths.

## Risks
The exported `blksys_finished` points at label `6`, after both success and failure paths converge, unlike the more common label `5`; fixup logic must expect that. nanoMIPS instruction encodings and register aliases make portability to ordinary MIPS assemblers impossible.

## Test/Build Signals
Signals include nanoMIPS build success, syscall result/error tests, interrupted syscall tests, and verification that `blksys_*` ranges match fixup expectations.
