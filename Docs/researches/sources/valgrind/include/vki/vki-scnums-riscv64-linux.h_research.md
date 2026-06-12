# Research: sources/valgrind/include/vki/vki-scnums-riscv64-linux.h

## Purpose

`vki-scnums-riscv64-linux.h` defines Linux syscall numbers for RISC-V 64-bit guests. The RISC-V table largely follows Linux asm-generic numbering, with a few RISC-V architecture-specific syscalls added in the architecture-specific range.

## Important APIs/Data Structures

- The file exports `__NR_*` constants for asm-generic syscall numbers used by riscv64.
- `__NR3264_*` aliases represent syscalls whose names vary between 32-bit and 64-bit generic tables, then final aliases such as `__NR_fcntl`, `__NR_statfs`, `__NR_fstat`, and `__NR_mmap` point at the 3264 forms.
- Modern constants include `statx`, `io_pgetevents`, `rseq`, io_uring, `clone3`, `close_range`, `faccessat2`, `memfd_secret`, and `futex_waitv`.
- RISC-V-specific entries include `__NR_riscv_hwprobe` and `__NR_riscv_flush_icache` relative to `__NR_arch_specific_syscall`.

## Control Flow

There is no runtime control flow. The preprocessor defines the riscv64 syscall table, followed by aliases that normalize generic `__NR_*` names to the `__NR3264_*` entries. Code including the header then sees a complete riscv64 namespace.

## Dependencies

The table is documented as derived from Linux 6.0 RISC-V UAPI headers and asm-generic `unistd.h`. It depends on the architecture-specific base macro used for `__NR_arch_specific_syscall` being defined in the table, and on Valgrind's riscv64 platform selecting this header only for 64-bit RISC-V guests.

## Integration Points

riscv64 syscall dispatch and generic Linux wrappers use these constants to decode guest `ecall` numbers. The alias layer integrates asm-generic naming with Valgrind's expected wrapper names. Architecture-specific syscall names integrate with riscv64 code that needs cache flush or hardware probe handling.

## Risks

Because riscv64 follows asm-generic numbering, updates may be expected to match shared Linux additions; missing new shared syscalls can cause unknown-syscall reports. The `__NR3264_*` aliasing must stay consistent with riscv64 being a 64-bit ABI. RISC-V-specific syscalls require special wrapper semantics beyond simple numeric recognition.

## Test/Build Signals

Build signals include successful riscv64 Linux target compilation and resolved aliases for all wrapper-referenced syscall names. Runtime signals include correct handling of basic asm-generic syscalls, `clone`, `execve`, `mmap`, `statx`, `rseq`, `clone3`, and riscv64-specific syscall recognition for `riscv_flush_icache` or `riscv_hwprobe`.
