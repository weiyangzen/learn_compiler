# Research: sources/valgrind/coregrind/m_syswrap/syscall-mips64-linux.S

## Purpose
This file implements the MIPS64 Linux client syscall trampoline. It executes guest syscalls with the client's signal mask and preserves MIPS64 return/error state.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It reads guest argument registers `r4` through `r11`, places the syscall number in `r2`, and writes `r2` and `r7` back to guest state. It uses `.int` or `.quad` exported label addresses depending on `VGABI_N32`.

## Control Flow
The trampoline saves input arguments on the stack, invokes `rt_sigprocmask`, branches on `$7` error, loads guest syscall arguments, executes `syscall`, commits `v0` and `a3`, restores `postmask`, and returns. Sigmask failure returns `0x8000`.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_mips64_linux`. It depends on MIPS64 Linux syscall ABI, `VKI_SIG_SETMASK == 3`, and `VGABI_N32` for label width.

## Integration Points
The trampoline supplies raw client syscall execution for MIPS64 syswrap and label ranges for interruption fixup. Result interpretation aligns with `VG_(mk_SysRes_mips64_linux)` in `m_syscall.c`.

## Risks
MIPS64 ABI variants differ in pointer width and calling convention. Incorrect `.int`/`.quad` label emission under N32 would break fixup lookup. Delay-slot and register-order mistakes can corrupt syscall number or error flag.

## Test/Build Signals
Useful signals are MIPS64 O32/N32/64 build coverage as applicable, syscall error-flag tests, multi-argument syscall tests, and signal interruption tests around the exported ranges.
