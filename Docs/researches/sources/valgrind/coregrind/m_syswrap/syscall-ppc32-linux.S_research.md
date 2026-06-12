# Research: sources/valgrind/coregrind/m_syswrap/syscall-ppc32-linux.S

## Purpose
This file implements the PPC32 Linux client syscall trampoline. It handles PPC `sc` syscall execution, CR0.SO error propagation, signal-mask switching, and interruption range export.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)`. It loads guest GPR3 through GPR8, puts the syscall number in GPR0, writes result GPR3, and stores CR0.SO into the guest CR field.

It exports standard `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` `.long` addresses.

## Control Flow
The function creates a stack frame, saves GPR28-GPR31, calls `rt_sigprocmask`, loads guest syscall arguments, executes `sc`, commits result and CR0.SO, restores `postmask`, and returns zero. Sigmask failure branches to a return value with `0x8000` set.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_ppc32_linux`. It depends on Linux PPC syscall convention and `VKI_SIG_SETMASK == 2`.

## Integration Points
This trampoline feeds PPC32 syswrap with raw client syscall behavior. PPC result normalization elsewhere relies on CR0.SO as the error indicator for `sc`.

## Risks
CR extraction uses `mfcr` and rotate/mask logic; any change can invert or lose error status. PPC condition-register state is client-visible through Valgrind's guest state and must be committed at the right lifecycle point.

## Test/Build Signals
Signals include PPC32 Linux build success, syscall success/error tests checking CR0.SO, signal interruption/restart tests, and six-argument syscall coverage.
