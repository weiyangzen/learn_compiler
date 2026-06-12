# Research: sources/valgrind/coregrind/m_syswrap/syswrap-amd64-linux.c

## Purpose
This file provides AMD64 Linux-specific syscall wrapper support and the AMD64 Linux syscall dispatch table for Valgrind. It covers clone/new-stack mechanics, architecture-specific PRE/POST wrappers, Linux variant syscall handling, and lookup of `SyscallTableEntry` by syscall number.

## Important APIs/Data Structures
Important functions and symbols include `ML_(call_on_new_stack_0_1)`, `do_syscall_clone_amd64_linux`, `VG_(cleanup_thread)`, architecture-specific wrappers for `sys_rt_sigreturn`, `sys_arch_prctl`, `sys_ptrace`, `sys_fadvise64`, `sys_mmap`, and `sys_syscall184`, plus `ML_(get_linux_syscall_entry)`. The main data structure is `static SyscallTableEntry syscall_table[]`, populated with `GEN*`, `LIN*`, and `PLAX*` wrapper macros.

## Control Flow
The stack-switch helper sets `%rsp`, clears integer registers, places the target argument in `%rdi`, and returns into the target function. `do_syscall_clone_amd64_linux` reshapes the C clone wrapper ABI into the Linux `clone` syscall ABI, handles the child path by calling the supplied function, and exits via `__NR_exit`. `sys_rt_sigreturn` restores signal frame state and prevents result writeback. `sys_arch_prctl` emulates FS/GS base set/get without entering the kernel. `sys_ptrace` annotates request-specific memory. `sys_mmap` delegates address-space validation to `ML_(generic_PRE_sys_mmap)`. Lookup returns a table entry only when the syscall number is in range and has a non-null `before` wrapper.

## Dependencies
The file depends on core Valgrind basics, thread state, address-space manager, scheduler, signal frame handling, syscall interfaces, tool interface, and Linux wrapper declarations. It uses Linux syscall numbers from `pub_core_vkiscnums.h`, VEX AMD64 guest state fields, Linux variant helpers, and generic wrapper macros.

## Integration Points
`ML_(get_linux_syscall_entry)` is the dispatch hook used by the Linux syscall wrapper driver. `do_syscall_clone_amd64_linux` integrates with Linux clone handling declared in `priv_syswrap-linux.h`. PRE/POST wrappers interact with memory-checking tools through `PRE_MEM_*` and `POST_MEM_WRITE`, and with signal handling through `VG_(sigframe_destroy)`.

## Risks
`sys_arch_prctl` directly writes user memory after `PRE_MEM_WRITE`; it relies on earlier memory checks and safe pointer behavior. The file maps many recent syscalls but intentionally leaves some as `sys_ni_syscall`, including `clone3` and `rseq`; table drift against kernel syscall numbers is a maintenance risk. The bproc variant at syscall 184 depends on `VG_(clo_kernel_variant)`.

## Test/Build Signals
Build signals include successful AMD64 Linux compilation and no missing syscall-number macros. Runtime signals should include clone parent/child behavior, `rt_sigreturn`, FS/GS `arch_prctl`, ptrace memory annotations, mmap address-space outcomes, syscall table lookup for populated and unpopulated entries, and representative recent syscalls such as `openat2` or `io_uring_*`.
