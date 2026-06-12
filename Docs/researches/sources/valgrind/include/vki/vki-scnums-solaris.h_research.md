# Research: sources/valgrind/include/vki/vki-scnums-solaris.h

## Purpose

`vki-scnums-solaris.h` defines Solaris syscall numbers and fasttrap encodings for Valgrind. It maps Solaris `SYS_*` and `T_*` constants into Valgrind's `__NR_*` naming convention while preserving a class bit for normal versus fasttrap calls.

## Important APIs/Data Structures

- `VG_SOLARIS_SYSCALL_CLASS_CLASSIC` and `VG_SOLARIS_SYSCALL_CLASS_FASTTRAP` identify normal `int $0x91` syscalls and fasttrap `int $0xD2` calls.
- `VG_SOLARIS_SYSCALL_CONSTRUCT_FASTTRAP()`, `VG_SOLARIS_SYSNO_CLASS()`, and `VG_SOLARIS_SYSNO_INDEX()` build and decode Valgrind's Solaris syscall representation.
- `__NR_*` macros map many Solaris `SYS_*` constants, including process, file, memory, LWP, socket, door, zone, timer, and event-port syscalls.
- Conditional macros such as `SOLARIS_SPAWN_SYSCALL`, `SOLARIS_FREALPATHAT_SYSCALL`, `SOLARIS_OLD_SYSCALLS`, `SOLARIS_GETHRT_FASTTRAP`, and `SOLARIS_GETZONEOFFSET_FASTTRAP` expose OS-version-dependent entries.

## Control Flow

The header first includes `config.h`, `<sys/syscall.h>`, and `<sys/trap.h>`. It defines class encoding helpers, then maps classic syscall constants from Solaris headers. Conditional blocks add syscalls removed from Solaris 11 but still relevant to illumos, plus optional fasttrap entries. Fasttrap definitions pack the class in the high byte and the trap number in the low bits.

## Dependencies

The file depends on Solaris system headers for `SYS_*` and `T_*` constants and on `config.h` for feature macros describing the target Solaris or illumos environment. It assumes Valgrind's Solaris platform code understands the packed fasttrap representation.

## Integration Points

Solaris syscall dispatch, wrappers, and door/fasttrap handling include this header to recognize intercepted calls. The normal syscall mappings integrate with generic Valgrind syscall naming, while fasttrap helpers integrate with Solaris-specific trap decoding. Old-syscall conditionals connect Valgrind to illumos compatibility behavior.

## Risks

Host headers define the authoritative `SYS_*` values, so mismatched build headers can change compiled constants. Optional macros must match the target runtime; otherwise Valgrind may miss valid Solaris or illumos syscalls. Fasttrap class encoding must remain distinct from classic syscall numbers to avoid dispatch collisions. Old Solaris syscalls are intentionally not usable by Valgrind core but may still need wrappers for guest binaries.

## Test/Build Signals

Build signals include successful Solaris/illumos compilation with the expected feature macros and available `SYS_*`/`T_*` constants. Runtime signals include correct handling of classic syscalls, LWP primitives, socket syscalls, door calls, and fasttraps such as high-resolution time. illumos compatibility tests should verify old syscall wrapper recognition when `SOLARIS_OLD_SYSCALLS` is enabled.
