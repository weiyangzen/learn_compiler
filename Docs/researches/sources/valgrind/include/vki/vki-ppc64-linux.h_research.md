# Research: sources/valgrind/include/vki/vki-ppc64-linux.h

## Purpose

`vki-ppc64-linux.h` defines Valgrind's PowerPC 64-bit Linux kernel-interface view. It supplies endian variants, scalar types, signal and register layouts, memory/file/socket/ioctl constants, stat and terminal structures, poll and context structures, SysV IPC records, and selected errno/terminal extensions.

## Important APIs and Data Structures

- ABI constants include both `VKI_BIG_ENDIAN` and `VKI_LITTLE_ENDIAN`, page size/max page values, `VKI_SHMLBA`, signal numbers, signal action flags, memory protection/mapping constants, file open/fcntl constants, resource limits, and socket constants.
- Signal structures include `vki_sigset_t`, `vki_old_sigaction`, `vki_sigaction_base`, `vki_sigaltstack`, and `vki_sigcontext`.
- Register and ELF declarations include `VKI_PPC_REG`, `vki_pt_regs`, `VKI_PT_*`, `VKI_ELF_NGREG`, `VKI_ELF_NFPREG`, `VKI_ELF_NVRREG`, `vki_elf_gregset_t64`, `vki_elf_fpregset_t`, and vector-register typedefs.
- System interface structures include `vki_stat`, `vki_stat64`, `vki_statfs`, `vki_winsize`, `vki_termio`, `vki_termios`, `vki_pollfd`, `vki_ucontext`, `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_ipc_kludge`, `vki_shmid64_ds`, and `vki_shminfo64`.
- Ioctl helpers include `_VKI_IOC`, `_VKI_IO`, `_VKI_IOR`, `_VKI_IOW`, `_VKI_IOWR`, and their `_BAD` variants.

## Control Flow

The file is a declaration header gated by `__VKI_PPC64_LINUX_H`. Architecture behavior is selected by compilation target and endianness, not by runtime code. Ioctl constants are computed by macro expansion using the PPC64-specific bit layout; the `_BAD` variants intentionally preserve compatibility with commands whose size argument is already encoded differently.

## Dependencies

The header depends on VKI base types such as `vki_size_t`, `vki_time_t`, `vki_uid_t`, `vki_gid_t`, `vki_stack_t`, `vki_loff_t`, and pointer annotations such as `__user`. Its declarations are copied from PowerPC Linux UAPI versions ranging from older ppc64 headers to later terminal and siginfo updates.

## Integration Points

Valgrind's PPC64 signal, ptrace, ELF core-note, ioctl, mmap, file flag, socket, and IPC handling depend on these values. `vki_sigaction_toK_t` and `vki_sigaction_fromK_t` describe the signal action wire format, while `vki_pt_regs` and the `VKI_PT_*` constants map guest register state at kernel boundaries.

## Risks

PPC64 supports big- and little-endian targets, so any consumer that assumes a single byte order can break structure interpretation. The vector register set has PPC-specific sizing, including split vector metadata; incorrect alignment or count values can corrupt context and core-note handling. Terminal ioctl numbers and `_VKI_IOC_*` size/direction bits must not be replaced by generic definitions.

## Test and Build Signals

Build signals include PPC64 big-endian and little-endian target compilation with no ABI type conflicts. Runtime signals include signal action round trips, `stat` structure translation with `VKI_STAT_HAVE_NSEC`, terminal ioctl coverage, ptrace register tests using `VKI_PT_*`, and ELF register-set tests for GPR/FPR/vector state.
