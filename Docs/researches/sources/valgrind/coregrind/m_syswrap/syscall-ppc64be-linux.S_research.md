# Research: sources/valgrind/coregrind/m_syswrap/syscall-ppc64be-linux.S

## Purpose
This file implements the big-endian PPC64 Linux client syscall trampoline. It follows the PPC64 ELFv1 function-descriptor model and preserves PPC `sc` result/error state under Valgrind's syscall masking protocol.

## Important APIs/Data Structures
The exported function descriptor is `ML_(do_syscall_for_client_WRK)`, with implementation label `.ML_(do_syscall_for_client_WRK)`. It loads guest GPR3 through GPR8, puts the syscall number in GPR0, writes result GPR3, and stores CR0.SO into guest CR.

It exports standard `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` `.quad` addresses.

## Control Flow
The trampoline creates an 80-byte stack frame, saves GPR28-GPR31, installs `sysmask` via `rt_sigprocmask`, executes the guest `sc`, commits GPR3 and CR0.SO, restores `postmask`, and returns zero. Sigmask failure returns with `0x8000` set.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_ppc64be_linux`. It depends on PPC64 big-endian ELFv1 `.opd` descriptors and `VKI_SIG_SETMASK == 2`.

## Integration Points
Syswrap main uses this trampoline for PPC64BE client syscall execution. The exported lifecycle ranges are used for signal interruption fixup, and the result/error convention aligns with PPC64 `SysRes` logic in `m_syscall.c`.

## Risks
Function descriptor setup is target-specific; using ELFv2 entry conventions here would fail. CR0.SO propagation is required for syscall error semantics. Stack frame layout must maintain ABI expectations for saved registers.

## Test/Build Signals
Build on PPC64BE Linux and run syscall success/error tests, CR0.SO validation, interrupted blocking syscall tests, and checks that exported range symbols resolve as function/data references correctly.
