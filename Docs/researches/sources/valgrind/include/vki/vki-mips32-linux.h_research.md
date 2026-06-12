# Research: sources/valgrind/include/vki/vki-mips32-linux.h

## Purpose

`vki-mips32-linux.h` supplies MIPS32-specific Linux kernel-interface definitions for Valgrind's VKI layer. It is included by `vki-linux.h` after generic POSIX kernel typedefs are available, and it fills in MIPS32 endian markers, page-size handling, signal ABI, memory/file constants, ioctl encoding, stat/termios layouts, IPC layouts, ptrace/register state, ELF state, and MIPS-specific error and ABI constants.

## Important APIs and Data Structures

- Endian and integer setup defines `VKI_LITTLE_ENDIAN` or `VKI_BIG_ENDIAN` from `_MIPSEL`/`_MIPSEB`, then defines `__vki_s8`, `__vki_u8`, `__vki_s16`, `__vki_u16`, `__vki_s32`, `__vki_u32`, `__vki_s64`, `__vki_u64`, plus public `vki_s*`/`vki_u*` aliases.
- Page constants expose runtime `extern UWord VKI_PAGE_SHIFT` and `extern UWord VKI_PAGE_SIZE`, with `VKI_PAGE_MASK`, `VKI_MAX_PAGE_SHIFT`, and `VKI_MAX_PAGE_SIZE`, reflecting MIPS32 runtime page-size detection.
- Signal ABI coverage includes `vki_sigset_t`, signal numbers, `VKI_SIGRTMIN/MAX`, `VKI_SA_*`, `VKI_SS_*`, `vki_old_sigaction`, `vki_sigaction`, `vki_sigaction_base`, `vki_sigaction_toK_t`, `vki_sigaction_fromK_t`, `vki_stack_t`, FP state helper structs, and `vki_sigcontext`.
- Memory and file constants include `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_AT_FDCWD`, `VKI_F_*`, `VKI_RLIMIT_*`, `VKI_RLIM_INFINITY`, socket options, sockios constants, and MIPS-specific `vki_stat`, `vki_stat64`, and `vki_statfs`.
- Terminal/ioctl support includes `vki_winsize`, `vki_termio`, `vki_termios`, `vki_cc_t`, `vki_speed_t`, `vki_tcflag_t`, MIPS ioctl bit layout macros, `_VKI_IO*` constructors/decoders, and many `VKI_TIOC*`, `VKI_TC*`, `VKI_FIO*` constants.
- IPC and process state include `vki_pollfd`, `vki_ucontext`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_ipc_kludge`, SysV IPC command constants, `vki_shmid64_ds`, `vki_shminfo64`, `vki_pt_regs`, ptrace constants, MIPS register-offset constants, ELF register set typedefs, and the MIPS-specific `vki_siginfo_t`.
- MIPS ELF/FP ABI support includes `VKI_EF_MIPS_FP64`, `VKI_MIPS_ABI_FP_*`, `vki_arch_elf_state`, `VKI_INIT_ARCH_ELF_STATE`, `vki_mips_elf_abiflags_v0`, `VKI_PT_MIPS_ABIFLAGS`, and FP mode enum values `VKI_FP_FRE`, `VKI_FP_FR0`, and `VKI_FP_FR1`.

## Control Flow

There is no runtime control flow in this header. Compile-time control selects endian constants, optional fields in `vki_pt_regs` based on MIPS kernel configuration macros such as `CONFIG_32BIT`, `CONFIG_CPU_HAS_SMARTMIPS`, `CONFIG_MIPS_MT_SMTC`, and `CONFIG_CPU_CAVIUM_OCTEON`, and marks `HAVE_ARCH_SIGINFO_T` so the generic Linux header does not define the generic signal-info layout. The `_VKI_IO*` macros form ioctl numbers at compile time and decode fields from existing ioctl numbers.

## Dependencies

The file includes `<config.h>` and depends on Valgrind build types such as `UWord`, plus `__user` and `_VKI_IOC_TYPECHECK` from the surrounding VKI include context. It also uses typedefs supplied by the MIPS32 POSIX-type header, including `vki_size_t`, `vki_pid_t`, `vki_uid_t`, `vki_timer_t`, `vki_clock_t`, `__vki_kernel_pid_t`, `__vki_kernel_key_t`, `__vki_kernel_uid_t`, `__vki_kernel_gid_t`, `__vki_kernel_mode_t`, `__vki_kernel_time_t`, and `__vki_kernel_fsid_t`. It is not a standalone system header; it is designed to be pulled into `vki-linux.h`.

## Integration Points

The primary integration point is `vki-linux.h`, which includes this file in the MIPS32 architecture branch after common POSIX aliases and before generic structures that depend on arch-specific definitions. By defining MIPS ioctl bit layout, signal layout, socket type values, errno values, stat layouts, and ELF register sets, it controls how Valgrind's Linux syscall wrappers handle guest MIPS32 memory and registers. It also influences generic conditional code through `VKI_LITTLE_ENDIAN`/`VKI_BIG_ENDIAN`, `ARCH_HAS_SOCKET_TYPES`, `HAVE_ARCH_SIGINFO_T`, and `VKI_INIT_ARCH_ELF_STATE`.

## Risks

MIPS32 has several high-risk ABI details: runtime page size, endian-dependent data layout, non-generic signal-info layout, unique socket type numbering, MIPS-specific ioctl direction/size bit fields, and stat/stat64 padding. Any mismatch can make Valgrind compute wrong memory accesses for syscalls or misread guest signal/register state. Optional `vki_pt_regs` fields guarded by kernel configuration macros can be risky if Valgrind's configuration does not match the target kernel ABI. The FP ABI state and `PT_MIPS_ABIFLAGS` definitions are also sensitive because loader and signal handling decisions may depend on them.

## Test and Build Signals

Build signals include successful MIPS32 little-endian and big-endian builds, correct resolution of `UWord`, `__user`, `vki_size_t`, `_VKI_IOC_TYPECHECK`, and `__vki_kernel_*` names, and no duplicate generic `vki_siginfo_t` definition. Runtime signals should include MIPS32 tests for signal delivery/alt stacks, `siginfo_t`, stat/stat64/statfs, mmap flags, fcntl/open flags, terminal ioctls, socket options, SysV IPC, ptrace register access, ELF FP ABI handling, and page-size-dependent memory behavior.
