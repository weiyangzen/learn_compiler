# Research: sources/valgrind/include/vki/vki-mips64-linux.h

## Purpose

`vki-mips64-linux.h` is Valgrind's MIPS64 Linux kernel-interface mirror. It records the constants, scalar aliases, signal layouts, file/socket/ioctl values, stat/IPCs, ptrace register numbering, siginfo layout, and selected errno/break codes that Valgrind must use when it emulates or forwards Linux kernel interactions for MIPS64 guests.

## Important APIs and Data Structures

- Endianness and MMU/cache constants: both `VKI_LITTLE_ENDIAN` and `VKI_BIG_ENDIAN` are declared for build variants, with `VKI_ICACHE`, `VKI_DCACHE`, `VKI_BCACHE`, `VKI_PAGE_MASK`, `VKI_MAX_PAGE_SHIFT`, `VKI_MAX_PAGE_SIZE`, and `VKI_SHMLBA`.
- Kernel-sized integer aliases include `__vki_s8/u8`, `__vki_s16/u16`, `__vki_s32/u32`, conditional `__vki_s64/u64`, and public `vki_s*`/`vki_u*` aliases.
- Signal ABI structures include `vki_sigset_t`, `vki_old_sigaction`, `vki_sigaction`, `vki_sigaction_base`, `vki_sigaltstack`, `_vki_fpstate`, and `vki_sigcontext`.
- Filesystem, terminal, and IPC structures include `vki_stat`, `vki_stat64`, `vki_statfs`, `vki_winsize`, `vki_termio`, `vki_termios`, `vki_pollfd`, `vki_ucontext`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_shmid64_ds`, and `vki_shminfo64`.
- Register/debug interfaces include `vki_pt_regs`, `VKI_MIPS64_EF_*` register indexes, ptrace request constants, ELF register-set typedefs, and `vki_siginfo`.

## Control Flow

The file is guarded by `__VKI_MIPS64_LINUX_H` and otherwise contains compile-time declarations. Conditional preprocessor branches choose the 64-bit scalar representation from `_MIPS_SIM`, which is critical for N32 versus N64 variants. Ioctl command values are built through `_VKI_IOC`, `_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, and `_VKI_IOWR`; consumers depend on those macros expanding to the MIPS ioctl encoding at compile time.

## Dependencies

This header assumes Valgrind's VKI environment has supplied kernel-style helper annotations such as `__user` and target-width base typedefs used by fields like `vki_size_t`, `vki_time_t`, `vki_pid_t`, and `vki_loff_t`. Its values are copied from several Linux MIPS UAPI headers, so correctness depends on matching the intended kernel ABI rather than host C library headers.

## Integration Points

The constants are integration points for syscall wrappers, signal delivery/return code, file-descriptor flag translation, mmap protection/mapping handling, terminal ioctl decoding, ptrace emulation, and IPC structure copying. The `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` aliases define the structure shape Valgrind uses when moving sigactions to and from the kernel.

## Risks

MIPS64 has multiple ABI modes and endian variants; using the wrong `_MIPS_SIM` branch can corrupt structure size, register state, and syscall argument interpretation. The ioctl bit allocation differs from generic Linux encodings, so reusing another architecture's `_VKI_IOC` layout would misdecode terminal and socket controls. The file has dense numeric definitions for signals, ptrace, errno, and break codes, where a single stale value can create subtle guest/kernel mismatches.

## Test and Build Signals

Useful build signals are successful MIPS64 target compilation with both endian configurations and with the intended `_MIPS_SIM` definitions. Runtime signals include correct signal mask/action round trips, valid `stat`/`stat64` copying, terminal ioctl decoding, ptrace register inspection using `VKI_MIPS64_EF_*`, and expected handling of cacheflush/break-related syscalls.
