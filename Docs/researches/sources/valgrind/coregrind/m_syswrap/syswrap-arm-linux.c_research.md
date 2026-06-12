# Research: sources/valgrind/coregrind/m_syswrap/syswrap-arm-linux.c

## Purpose
This file implements ARM Linux-specific syscall wrapper support and the ARM Linux syscall dispatch table for Valgrind. It handles ARM clone/new-stack ABI glue, ARM TLS and cacheflush private syscalls, ARM-specific stat and ptrace variants, signal return wrappers, and lookup of syscall numbers.

## Important APIs/Data Structures
Important symbols include `ML_(call_on_new_stack_0_1)`, `do_syscall_clone_arm_linux`, `VG_(cleanup_thread)`, static `sys_set_tls`, PRE wrappers for `sys_mmap2`, `sys_stat64`, `sys_lstat64`, `sys_fstatat64`, `sys_fstat64`, `sys_sigreturn`, `sys_rt_sigreturn`, `sys_sigsuspend`, `sys_set_tls`, `sys_cacheflush`, and `sys_ptrace`, plus `ML_(get_linux_syscall_entry)`. The dispatch data includes `static SyscallTableEntry syscall_main_table[]` and out-of-line entries `ste___ARM_set_tls` and `ste___ARM_cacheflush`.

## Control Flow
The new-stack assembly moves to the supplied stack, sets LR and the first argument, clears general registers, and branches to the target. The clone assembly stores the function and argument on the child stack, reshapes arguments for `__NR_clone`, returns normally in the parent, and in the child calls the function then exits with `__NR_exit`. The wrappers annotate syscall arguments and memory effects; signal-return wrappers destroy Valgrind signal frames and suppress normal result writeback. `sys_set_tls` writes `guest_TPIDRURO` and, for the Android no-hardware-TLS variant, performs the actual `__NR_ARM_set_tls` syscall. `ML_(get_linux_syscall_entry)` first checks the dense table, then handles ARM private syscall numbers separately.

## Dependencies
The file depends on core Valgrind thread state, syscall, scheduler, signal frame, translation table, tool interface, generic wrappers, Linux wrappers, and Linux syscall numbers. It uses ARM VEX guest state fields and kernel variant checks through `KernelVariantiS`.

## Integration Points
The syscall table is the ARM Linux platform dispatch point for the generic Linux syscall wrapper driver. `sys_cacheflush` integrates with the translation cache by discarding translations for flushed instruction ranges. `sys_set_tls` integrates with guest TLS state and Android emulator kernel-helper behavior. `VG_(sigframe_destroy)` connects ARM signal return to Valgrind's signal delivery machinery.

## Risks
The syscall table contains historical comments warning that some earlier copied syscall-number comments are bogus, so maintainers must trust `__NR_*` macros over nearby comments. Android no-hardware-TLS support can conflict with host TLS needs, as noted in comments. Cacheflush range arithmetic uses a paranoia `+1` and must avoid overflow or excessive discard ranges.

## Test/Build Signals
Build signals include ARM Linux compilation and successful resolution of dense plus private syscall entries. Runtime signals should include clone child start/exit, TLS set on normal and Android no-hw-TLS variants, cacheflush invalidation, ARM ptrace register-set annotations, stat64 wrappers, and signal/rt-signal return behavior.
