# Research: sources/valgrind/include/vki/vki-s390x-linux.h

## Purpose

`vki-s390x-linux.h` defines the IBM s390x Linux kernel-interface ABI that Valgrind uses. It covers scalar types, big-endian page constants, signal and sigcontext records, memory/file/socket/ioctl values, stat and terminal structures, ptrace/user register layouts, ELF capability flags, user context, IPC records, and selected errno/terminal constants.

## Important APIs and Data Structures

- Architecture constants include `VKI_BIG_ENDIAN`, `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MAX_PAGE_SIZE`, `VKI_SHMLBA`, `VKI_MAX_ERRNO`, signal numbers and action flags, `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, fcntl constants, socket constants, and terminal ioctls.
- Signal and context structures include s390-specific signal stack/register helper typedefs, `vki_sigcontext`, `vki_sigset_t`, `vki_old_sigaction`, `vki_sigaction`, `vki_k_sigaction`, `vki_sigaltstack`, and `vki_ucontext`.
- File and terminal structures include multiple `vki_stat` forms from the s390 UAPI history, `vki_stat64`, `vki_statfs`, `vki_winsize`, `vki_termio`, `vki_termios`, and `vki_pollfd`.
- Register/debug interfaces include `VKI_NUM_GPRS`, `VKI_NUM_FPRS`, `VKI_NUM_CRS`, `VKI_NUM_ACRS`, s390 register typedefs, `vki_user_regs_struct`, `VKI_PTRACE_PEEKUSR_AREA`, `VKI_PTRACE_POKEUSR_AREA`, and ELF register-set typedefs.
- Hardware capability flags include `VKI_HWCAP_S390_TE`, `VKI_HWCAP_S390_VXRS`, `VKI_HWCAP_S390_VXRS_EXT`, `VKI_HWCAP_S390_VXRS_EXT2`, `VKI_HWCAP_S390_DFLT`, and `VKI_HWCAP_S390_NNPA`.

## Control Flow

The include guard `__VKI_S390X_LINUX_H` protects the declarations. There is no runtime control flow; the file composes a target ABI from sequential UAPI-derived sections. Ioctl constants are built through `_VKI_IOC` and `_VKI_IO*` helpers using the s390/generic Linux bit layout, while signal-action typedefs select `struct vki_sigaction` as the to-kernel and from-kernel layout.

## Dependencies

The header relies on VKI base types and annotations such as `vki_size_t`, `vki_time_t`, `vki_uid_t`, `vki_gid_t`, `vki_pid_t`, `vki_loff_t`, `vki_stack_t`, and `__user`. It combines older s390 UAPI definitions with newer ioctl and hardware-capability updates, so internal consistency is more important than matching the host's installed headers.

## Integration Points

This header is used wherever Valgrind needs s390x signal frames, ptrace register areas, ELF hardware capability interpretation, mmap and file flag translation, terminal/socket ioctl decoding, stat/stat64 copying, and SysV IPC structure handling.

## Risks

s390x is big-endian and has distinctive register-area layouts; treating it like a generic little-endian 64-bit target would corrupt ptrace and signal state. The file includes legacy and newer stat/signal definitions, so consumers must use the intended structure names for each syscall. Hardware capability constants affect feature detection and must match the guest kernel ABI.

## Test and Build Signals

Build signals include successful s390x target compilation with no duplicate struct conflicts. Runtime signals include correct signal delivery/return, ptrace user-area peeks and pokes, ELF HWCAP reporting, terminal ioctl decoding, `stat`/`stat64` marshalling, and IPC structure copy tests under big-endian execution.
