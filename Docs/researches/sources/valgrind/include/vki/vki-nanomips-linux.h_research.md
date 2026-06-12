# Research: sources/valgrind/include/vki/vki-nanomips-linux.h

## Purpose

`vki-nanomips-linux.h` defines the nanoMIPS Linux kernel ABI view used by Valgrind. It is a compact architecture header that supplies endian/page constants, signal numbers and layouts, mmap/open/fcntl/socket/ioctl constants, IPC records, register indexes, ELF metadata, siginfo, errno values, and nanoMIPS-specific ABI flags.

## Important APIs and Data Structures

- ABI constants include `VKI_LITTLE_ENDIAN`, `VKI_BIG_ENDIAN`, page mask/max page values, `VKI_SHMLBA`, `VKI_RLIM_INFINITY`, and nanoMIPS ELF flags `VKI_EF_NANOMIPS_ABI` and `VKI_EF_NANOMIPS_ABI_P32`.
- Signal API mirrors generic Linux numbering through `VKI_SIG*`, `VKI_SIG_BLOCK`, `VKI_SIG_UNBLOCK`, `VKI_SIG_SETMASK`, `VKI_SA_*`, and `VKI_SS_*`.
- Data structures include `vki_sigset_t`, `vki_old_sigaction`, `vki_sigaction_base`, `vki_sigaltstack`, `vki_sigcontext`, `vki_winsize`, `vki_termio`, `vki_termios`, `vki_f_owner_ex`, `vki_pollfd`, `vki_ucontext`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_ipc_kludge`, `vki_shmid64_ds`, `vki_shminfo64`, and `vki_siginfo`.
- Register and ELF surfaces include `VKI_MIPS32_EF_*`, `VKI_ELF_NGREG`, `VKI_ELF_NFPREG`, `vki_elf_gregset_t`, and `vki_elf_fpregset_t`.
- Ioctl support is expressed through `_VKI_IOC*` sizing/shift macros and terminal/socket ioctl constants.

## Control Flow

The header is protected by `__VKI_NANOMIPS_LINUX_H` and provides only preprocessor and type declarations. Ioctl constants are derived through `_VKI_IOC`, `_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, and `_VKI_IOWR`, which encode command direction, type, number, and argument size at compile time. There is no runtime path; architecture selection happens before this header is included.

## Dependencies

The declarations depend on VKI base types such as `vki_size_t`, `vki_stack_t`, `vki_pid_t`, `vki_uid_t`, `vki_gid_t`, `vki_time_t`, `vki_loff_t`, and `__user`. The numeric content is a Linux nanoMIPS/MIPS UAPI snapshot, with generic Linux pieces reused where nanoMIPS follows common definitions.

## Integration Points

This header feeds nanoMIPS syscall wrapping, signal frame construction, `mmap`/`open` flag decoding, terminal and socket ioctl classification, IPC marshalling, ptrace register mapping, and ELF auxiliary-vector interpretation. The `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` aliases define the signal-action wire format used by Valgrind's kernel boundary.

## Risks

nanoMIPS uses a P32-oriented ABI with MIPS-derived but not always identical values; accidental substitution of MIPS32 or generic constants can break flags, register offsets, or ioctl handling. The file declares both endian macros for variant support, so downstream code must select target endianness consistently. The placeholder `VKI_ELF_NFPREG` and compact floating-point treatment are notable areas where assuming a full MIPS FPU layout would be unsafe.

## Test and Build Signals

Build signals include successful nanoMIPS target compilation and absence of duplicate/undefined VKI type errors. Behavioral signals include correct syscall flag translation, signal action and siginfo layout checks, terminal ioctl command decoding, ptrace register-number mapping through `VKI_MIPS32_EF_*`, and ELF ABI flag recognition for nanoMIPS P32 binaries.
