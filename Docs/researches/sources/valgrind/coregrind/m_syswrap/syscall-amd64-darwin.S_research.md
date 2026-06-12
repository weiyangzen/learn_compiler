# Research: sources/valgrind/coregrind/m_syswrap/syscall-amd64-darwin.S

## Purpose
This assembly file implements amd64 Darwin client-syscall trampolines. It runs UNIX, Mach, and machine-dependent client syscalls under the client's temporary signal mask and exports precise instruction ranges for interrupted-syscall fixup.

## Important APIs/Data Structures
Exports are `ML_(do_syscall_for_client_unix_WRK)`, `ML_(do_syscall_for_client_mach_WRK)`, and `ML_(do_syscall_for_client_mdep_WRK)`. The `DO_SYSCALL` macro generates the shared sequence for the three syscall classes.

The code reads and writes `VexGuestAMD64State` fields through `OFFSET_amd64_*` constants, stores UNIX carry flag status through the `cflag` pointer, and exports class-qualified `ML_(blksys_setup_*)`, `ML_(blksys_restart_*)`, `ML_(blksys_complete_*)`, `ML_(blksys_committed_*)`, and `ML_(blksys_finished_*)` label addresses.

## Control Flow
The trampoline saves arguments, calls Darwin `__pthread_sigmask` to install `sysmask`, loads guest syscall arguments from VEX state, pushes two stack arguments and a return address from guest RSP, executes `syscall`, commits `%rax` and `%rdx` back to guest state, records carry for UNIX calls, restores `postmask`, and returns zero. Sigmask failures return `0x8000 | error`.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, and is compiled only for `VGP_amd64_darwin`. It depends on Darwin's `__NR___pthread_sigmask`, `VKI_SIG_SETMASK == 3`, and amd64 syscall ABI using `%r10` instead of `%rcx`.

## Integration Points
The exported `blksys_*` ranges are consumed by syscall interruption fixup logic. The Darwin syscall wrapper layer chooses the UNIX/Mach/MDEP entry point based on syscall class and reads the carry/result fields after return.

## Risks
The stack-argument setup differs between UNIX and non-UNIX paths; imbalance would corrupt Valgrind's stack. The labels must stay aligned with fixup expectations. Darwin syscall class handling must match the syscall-number classification in wrapper code.

## Test/Build Signals
Build signals include successful amd64 Darwin assembly with no executable stack. Runtime signals include interrupted UNIX syscall restart, Mach trap completion, MDEP trap completion, carry flag propagation, and sigmask failure reporting.
