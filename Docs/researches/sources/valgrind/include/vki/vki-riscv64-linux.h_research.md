# Research: sources/valgrind/include/vki/vki-riscv64-linux.h

## Purpose

`vki-riscv64-linux.h` is Valgrind's RISC-V 64-bit Linux ABI header. It mirrors Linux generic and RISC-V UAPI definitions for integer types, page and signal constants, memory/file/socket/ioctl values, stat and terminal structures, ptrace register layouts, floating-point state, user context, SysV IPC records, and generic errno values.

## Important APIs and Data Structures

- Architecture constants include `VKI_LITTLE_ENDIAN`, `VKI_PAGE_SHIFT`, `VKI_PAGE_SIZE`, `VKI_MAX_PAGE_SIZE`, `VKI_SHMLBA`, `VKI_SIG*`, `VKI_SA_*`, `VKI_PROT_*`, `VKI_MAP_*`, `VKI_O_*`, `VKI_F_*`, `VKI_RLIMIT_*`, socket constants, and terminal ioctl constants.
- Signal structures include `vki_sigset_t`, `vki_sigaction_base`, `vki_sigaltstack`, and `vki_sigcontext`.
- Filesystem and terminal structures include `vki_stat`, `vki_statfs`, `vki_winsize`, `vki_termio`, `vki_termios`, and `vki_pollfd`.
- Register and floating-point state includes `vki_user_regs_struct`, `__vki_riscv_f_ext_state`, `__vki_riscv_d_ext_state`, `__vki_riscv_q_ext_state`, the RISC-V FP-state union, and ELF register-set typedefs.
- IPC structures include `vki_ipc64_perm`, `vki_semid64_ds`, `vki_msqid64_ds`, `vki_shmid64_ds`, and `vki_shminfo64`.

## Control Flow

The header is guarded by `__VKI_RISCV64_LINUX_H` and contains compile-time constants and layouts only. It follows generic Linux UAPI sections for many interfaces, with RISC-V-specific ptrace, signal context, ELF, and user-context definitions. Ioctl command numbers are encoded by `_VKI_IOC` and the `_VKI_IO*` convenience macros using the generic 14-bit size, 2-bit direction layout.

## Dependencies

The file depends on VKI base typedefs and annotations such as `vki_size_t`, `vki_time_t`, `vki_stack_t`, `vki_loff_t`, `vki_pid_t`, and `__user`. Because RISC-V uses many asm-generic Linux interfaces, consumers must still respect the RISC-V-specific register and floating-point structures declared here.

## Integration Points

This header integrates with RISC-V syscall wrappers, signal frame construction, floating-point context preservation, ptrace register copying, ELF core-note generation, file and mmap flag handling, socket/terminal ioctl decoding, and IPC structure marshalling.

## Risks

The RISC-V floating-point union has F, D, and Q extension state variants; assuming one fixed state size can break signal or ptrace paths. `VKI_ELF_NGREG` is computed from the guest register structure, so type-layout mistakes propagate to core-note and register-set code. Newer generic Linux constants in this file must stay compatible with the syscall-number table used by the same target.

## Test and Build Signals

Build signals include successful riscv64 target compilation and correct type sizes for register and FP-state structures. Runtime signals include signal context round trips, ptrace GPR/FPR reads and writes, terminal ioctl decoding, `stat`/`statfs` marshalling, and tests that exercise generic Linux syscalls with RISC-V register calling conventions.
