# Research: sources/valgrind/coregrind/m_syswrap/syswrap-mips64-linux.c

## Purpose

This file implements the MIPS64 Linux syscall wrapper layer for Valgrind. It provides MIPS64 clone assembly, TLS setup, selected platform-specific PRE/POST wrappers, and a large MIPS64 syscall table that maps Linux syscall numbers to generic, Linux, or MIPS-local handlers.

## Important APIs and Data Structures

- `ML_(call_on_new_stack_0_1)` switches stacks and jumps to a target function using MIPS64 register conventions.
- `do_syscall_clone_mips64_linux` performs the raw clone syscall with MIPS64 argument reshuffling and child-function startup behavior.
- `VG_(cleanup_thread)` is the MIPS64 cleanup hook and is empty.
- `sys_set_tls(ThreadId tid, Addr tlsptr)` writes the thread-local pointer to `guest_ULR`.
- Custom wrappers include `sys_sched_rr_get_interval`, `sys_cacheflush`, `sys_reboot`, `sys_sethostname`, `sys_ptrace`, `sys_mmap`, `sys_rt_sigreturn`, `sys_set_thread_area`, `sys_pipe`, `sys_prctl`, and `sys_fadvise64`.
- `syscall_main_table[]` is the MIPS64 Linux dispatch table.
- `ML_(get_linux_syscall_entry)(UInt sysno)` returns a syscall table entry for the shared dispatcher.

## Control Flow

Clone assembly saves callee state, adjusts the child stack, stores the target function and argument there, rearranges clone arguments into the kernel ABI, places the raw clone syscall number in `v0`, executes `syscall`, and branches into either parent/error return or child function execution followed by raw exit. The implementation uses hard-coded syscall numbers for clone and exit in the assembly body.

Wrappers follow the shared Valgrind pattern. PRE handlers print trace text, annotate register and memory accesses with `PRE_REG_READ*`, `PRE_MEM_WRITE`, or `PRE_MEM_READ`, set driver flags such as `SfMayBlock`, and either complete locally or hand the call to the kernel. POST handlers annotate kernel-written memory or update Valgrind fd state.

`sys_mmap` delegates to `ML_(generic_PRE_sys_mmap)` because MIPS64 uses register arguments and does not need the MIPS32 local mmap helper. `sys_rt_sigreturn` backs the PC over the syscall for diagnostics/restart consistency, destroys the realtime signal frame, suppresses result writeback, and requests a signal poll. `sys_cacheflush` discards translations and completes successfully without a kernel call.

`sys_prctl` locally handles MIPS FP register mode. `PR_SET_FP_MODE` allows only `VKI_PR_FP_MODE_FR`, checks host support through `VG_(machine_get_VexArchInfo)`, updates `guest_CP0_status` for all live threads when the mode changes, and discards all translations. `PR_GET_FP_MODE` reports the current FR bit. Other prctl operations delegate to the Linux generic wrapper.

The syscall table is indexed directly by syscall number. The first comment shows the table starts around the MIPS64 syscall range (`read` at 5000), but the lookup itself assumes the `__NR_*` constants used in the initializer resolve to valid array indices for this build configuration.

## Dependencies

The file depends on Valgrind core headers for VEX guest state, syscall macros, signal frames, address-space management, translation invalidation, thread state, machine capabilities, and Linux generic wrappers. It uses `priv_syswrap-generic.h`, `priv_syswrap-linux.h`, and `priv_syswrap-main.h` for wrapper declarations and integration contracts.

`syswrap-main.c` supplies the MIPS64 canonical ABI conversion: syscall number in `r2`, arguments in `r4`-`r11`, status readback from `r2`, `r3`, and `r7`, and result writeback to those same registers. Restart handling in the main file backs `guest_PC` over a 4-byte MIPS syscall instruction.

## Integration Points

`ML_(get_linux_syscall_entry)` is the file's exported dispatch hook. `PLAX_` and `PLAXY` table entries select MIPS-local wrappers; `GEN*` and `LIN*` entries select shared wrappers. The clone symbol `do_syscall_clone_mips64_linux` is consumed by the generic Linux clone wrapper. `sys_set_tls` integrates with the `set_thread_area` syscall and VEX `guest_ULR`.

MIPS64-specific result behavior is coordinated with `syswrap-main.c`: `sys_pipe` expects the two pipe fds in `RES` and `sr_ResEx(status->sres)`, and the main writeback path writes `v0`, `v1`, and `a3`. `sys_rt_sigreturn` relies on the shared signal-frame machinery and on `SfNoWriteResult` so the dispatcher does not overwrite restored guest registers.

The table has conditional N32 entries under `VGABI_N32`, so the same source supports MIPS64 ABI variants with different syscall availability.

## Risks

- The clone assembly uses hard-coded raw syscall numbers and hand-written register movement. That makes it sensitive to ABI variant assumptions.
- `ML_(get_linux_syscall_entry)` compares `sysno` directly with `syscall_main_table_size`; this only works if the included syscall-number constants and table layout are normalized for the target ABI.
- `sys_prctl(PR_SET_FP_MODE)` updates global thread architectural state and discards all translations; partial updates or incorrect host capability checks would affect floating-point execution.
- `sys_cacheflush` models cache flush as translation invalidation only, which is appropriate for Valgrind but not a full kernel cache operation.
- `sys_rt_sigreturn` mutates PC via `ML_(fixup_guest_state_to_restart_syscall)` before destroying the signal frame; incorrect restart assumptions would make signal-return debugging misleading.
- Pointer and size annotations use native `long`/`unsigned long`; ABI mismatches between N64 and N32 must be guarded by the build configuration.

## Test and Build Signals

Compilation under `VGP_mips64_linux`, with and without `VGABI_N32` where supported, is the first signal. Linkage should resolve `do_syscall_clone_mips64_linux`, `ML_(call_on_new_stack_0_1)`, and all wrapper table references.

Runtime coverage should include clone/thread creation, TLS setup, realtime signal return, ptrace peek/getregset paths, pipe dual-fd handling, mmap success and failure, cacheflush invalidation, FP-mode prctl, blocking wrappers such as reboot and scheduler interval, and a broad syscall-table smoke test. Unhandled syscalls should appear through the main driver's missing-wrapper warning.
