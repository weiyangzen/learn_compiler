# Research: sources/valgrind/include/vki/vki-posixtypes-mips64-linux.h

## Purpose

`vki-posixtypes-mips64-linux.h` defines MIPS Linux POSIX base types for MIPS64-related Valgrind builds. It captures ABI-sensitive typedefs for inode/link counts, modes, offsets, process and IPC IDs, UID/GID fields, sizes, pointer differences, times, device addresses, large offsets, old device IDs, and filesystem IDs.

## Important APIs and Data Structures

- Base typedefs include `__vki_kernel_ino_t`, `__vki_kernel_mode_t`, `__vki_kernel_nlink_t`, `__vki_kernel_off_t`, `__vki_kernel_pid_t`, `__vki_kernel_ipc_pid_t`, `__vki_kernel_uid_t`, and `__vki_kernel_gid_t`.
- `_MIPS_SZLONG` selects widths for `__vki_kernel_nlink_t`, `__vki_kernel_size_t`, `__vki_kernel_ssize_t`, and `__vki_kernel_ptrdiff_t`.
- Time and clock typedefs include `__vki_kernel_time_t`, `__vki_kernel_suseconds_t`, `__vki_kernel_clock_t`, `__vki_kernel_timer_t`, and `__vki_kernel_clockid_t`.
- Compatibility typedefs include `__vki_kernel_uid16_t`, `__vki_kernel_gid16_t`, `__vki_kernel_uid32_t`, `__vki_kernel_gid32_t`, old UID/GID aliases, and `__vki_kernel_old_dev_t`.
- `__vki_kernel_fsid_t` changes its element type based on `_MIPS_SZLONG`.

## Control Flow

The only meaningful branching is preprocessor selection on `_MIPS_SZLONG`. Those branches adapt typedef widths and `__vki_kernel_fsid_t` layout for 32-bit-long versus 64-bit-long MIPS ABI modes. There is no runtime behavior.

## Dependencies

The header depends on compiler-provided `_MIPS_SZLONG`, which must match the selected MIPS ABI. It is otherwise self-contained and is consumed by larger MIPS VKI headers that use these typedefs in kernel-facing structures.

## Integration Points

This file is foundational for MIPS64 stat, IPC, signal, filesystem, and resource structure declarations. It is especially important for Valgrind builds that distinguish N32-style and N64-style MIPS data models while sharing MIPS64 kernel-interface code.

## Risks

The `_MIPS_SZLONG` branches are high risk: choosing the wrong branch changes size, ssize, pointer-difference, link-count, and filesystem-ID layout. MIPS ABI variants are easy to conflate, and structure corruption here can appear later as incorrect syscall results or signal-frame decoding failures.

## Test and Build Signals

Build signals include successful MIPS64/N32 and MIPS64/N64 target compilation with the expected `_MIPS_SZLONG` value. Runtime signals include correct stat link counts, filesystem IDs, IPC permissions, file offsets, and time fields under each supported MIPS64 ABI mode.
