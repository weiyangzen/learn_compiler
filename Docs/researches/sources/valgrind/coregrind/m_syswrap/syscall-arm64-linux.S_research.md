# Research: sources/valgrind/coregrind/m_syswrap/syscall-arm64-linux.S

## Purpose
This file implements the ARM64 Linux client syscall trampoline. It brackets guest syscalls with signal-mask changes, commits the raw result to guest state, and exposes interruption labels.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It reads guest `X0` through `X5`, places the syscall number in `x8`, and writes the return value to guest `X0`.

The standard `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` symbols point to labels around setup, syscall, result commit, reblock, and return.

## Control Flow
The trampoline saves incoming parameters and callee-saved pairs, performs `rt_sigprocmask(SIG_SETMASK, sysmask, postmask)`, loads the syscall arguments from guest state, issues `svc 0`, writes `x0` back to guest state, restores `postmask`, and returns zero. Negative sigmask results branch to a `0x8000` failure return.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_arm64_linux`. It depends on Linux ARM64 syscall numbering and `VKI_SIG_SETMASK == 2`.

## Integration Points
This trampoline integrates with Linux syswrap main for guest syscall execution and with signal fixup via `blksys_*` labels. Result normalization is handled outside this file.

## Risks
Only `X0` is committed, matching Linux's single result. If an ABI-specific syscall side effect required additional registers, this path would lose it. Stack restore order must match the saved pairs exactly.

## Test/Build Signals
Signals include ARM64 Linux build success, syscalls with six arguments, negative error returns, blocking syscall interruption, and signal-mask restoration after syscall completion.
