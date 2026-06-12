# Research: sources/valgrind/include/vki/vki-scnums-mips64-linux.h

## Purpose

`vki-scnums-mips64-linux.h` defines Linux syscall numbers for MIPS64 targets. It covers both the 64-bit ABI and the N32 ABI, whose syscall ranges and table offsets differ, allowing a single header to serve multiple MIPS64 Valgrind builds.

## Important APIs/Data Structures

- `VGABI_64` selects the 64-bit syscall table with `__NR_Linux` set to `5000`.
- `VGABI_N32` selects the N32 syscall table with `__NR_Linux` set to `6000`.
- Each ABI branch defines `__NR_*` constants for core file/process/memory syscalls, networking, IPC, signals, extended attributes, `openat`-style calls, `statx`, `rseq`, io_uring, pidfd, Landlock, futex wait/wake/requeue additions, mount APIs, LSM attribute calls, `mseal`, and file attribute calls.
- The final `#error unknown mips64 abi` enforces that callers define a supported ABI selector.

## Control Flow

There is no runtime flow. Inclusion enters one preprocessor branch based on the active ABI macro. The chosen branch creates a complete set of syscall-number constants with the correct MIPS64 base offset. If neither ABI macro is present, compilation stops.

## Dependencies

The numeric tables are derived from Linux MIPS UAPI syscall definitions. The header relies on Valgrind's configure/build system defining exactly one of `VGABI_64` or `VGABI_N32` for MIPS64. Wrapper code also depends on the chosen ABI because argument layouts and structure widths can differ even when syscall names overlap.

## Integration Points

MIPS64 syscall dispatch, syscall wrapper tables, and ABI-specific platform code include this header to interpret guest syscall numbers. The ABI split integrates with Valgrind's MIPS frontend and Linux kernel-interface layer, which must agree on whether the guest is using 64-bit or N32 numbering.

## Risks

Selecting the wrong ABI branch would shift nearly every syscall by the wrong base and corrupt dispatch. Shared names can have ABI-specific argument layouts, so wrapper support must be reviewed alongside numeric updates. The N32 table is large and has different historical gaps from the 64-bit table, making manual updates error-prone. New high-numbered syscalls can be present numerically before Valgrind has semantic wrappers for their arguments.

## Test/Build Signals

Build signals include separate successful MIPS64 `VGABI_64` and `VGABI_N32` builds, plus intentional failure if no ABI is selected. Runtime signals include smoke tests for `read`, `write`, `mmap`, `clone`, `execve`, socket syscalls, `statx`, io_uring syscall recognition, and no unknown-syscall regressions for both ABI modes.
