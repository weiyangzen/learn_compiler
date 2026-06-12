# Research: sources/valgrind/include/vki/vki-scnums-shared-linux.h

## Purpose

`vki-scnums-shared-linux.h` centralizes Linux syscall numbers that are shared across multiple architectures, especially newer asm-generic additions. It reduces duplication for architectures whose tables use the common high-numbered syscall assignments.

## Important APIs/Data Structures

- The exported interface is a short set of `__NR_*` macros for modern shared syscalls.
- Covered groups include pidfd, io_uring, new mount API, `clone3`, `close_range`, `openat2`, `faccessat2`, `epoll_pwait2`, Landlock, `memfd_secret`, `cachestat`, `fchmodat2`, `statmount`, `listmount`, LSM attribute syscalls, `mseal`, and file attribute syscalls.

## Control Flow

The file is an include-guarded macro list. There is no branching or runtime behavior; architectures that include it receive the shared numeric definitions directly.

## Dependencies

The definitions are derived from Linux asm-generic syscall numbering. The file depends on including architecture headers choosing it only when those numbers are actually shared by that architecture. It has no local includes and no data types.

## Integration Points

Architecture-specific Linux syscall-number headers can include or mirror these values to keep newer syscall additions consistent. Generic Linux syscall wrappers use the shared `__NR_*` names to compile across architectures when the architecture defines the same number.

## Risks

The word "shared" is conditional on architecture ABI; not every Linux port uses these exact numbers. Adding a syscall here does not automatically make the wrapper semantics correct for all architectures. Gaps in the high-number range are intentional and should not be filled without confirming kernel numbering.

## Test/Build Signals

Build signals include successful compilation of all architectures that include this header and no duplicate macro conflicts. Runtime signals include correct recognition of modern shared syscalls such as `io_uring_setup`, `clone3`, `openat2`, Landlock operations, `statmount`, and `mseal` on architectures that advertise these numbers.
