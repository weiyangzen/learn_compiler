# Research: sources/valgrind/include/vki/vki-scnums-ppc64-linux.h

## Purpose

`vki-scnums-ppc64-linux.h` defines Linux syscall numbers for 64-bit PowerPC guests. It supplies Valgrind with the ppc64 syscall namespace used to decode, dispatch, and wrap guest kernel calls.

## Important APIs/Data Structures

- The exported interface is a flat set of `__NR_*` macro constants.
- The table begins with long-standing Unix and Linux syscalls and extends through PowerPC-specific and modern kernel interfaces.
- Notable entries include `__NR_switch_endian`, `__NR_io_pgetevents`, SysV IPC split calls such as `__NR_semctl`, `__NR_shmctl`, and `__NR_msgctl`, plus `statx`, protection keys, `rseq`, and `futex_waitv`.

## Control Flow

The header contains no executable logic or ABI branches. Once included, the preprocessor defines ppc64 syscall numbers inside the include guard. Wrapper code then uses these constants in compile-time tables or switch cases.

## Dependencies

The values are derived from Linux PowerPC UAPI syscall definitions. The build system must include this header only for ppc64 Linux targets. Correct use also depends on matching ppc64 type layouts in the relevant `vki-ppc64-linux.h` and generic Linux kernel-interface headers.

## Integration Points

This file connects ppc64 guest instruction/syscall decoding to Valgrind's generic Linux syscall wrapper layer. It shares many syscall names with ppc32 but not always the same handling details, so the ppc64 dispatcher and wrappers must include the correct architecture-specific header.

## Risks

ppc64 and ppc32 numbering are similar in many places but not interchangeable. SysV IPC and newer syscall additions must stay synchronized with wrappers; otherwise Valgrind can report valid guest syscalls as unknown or use the wrong argument decoder. ABI details such as pointer width and structure padding remain outside this file but are tightly coupled to each number.

## Test/Build Signals

Build signals include successful ppc64 Linux builds and no missing syscall-number macros in wrapper tables. Runtime signals include clean execution of ppc64 smoke tests exercising descriptor I/O, process creation, memory mapping, signals, SysV IPC, `statx`, `rseq`, and modern futex wait support where available.
