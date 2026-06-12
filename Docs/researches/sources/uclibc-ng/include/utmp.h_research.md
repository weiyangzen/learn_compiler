# Research: sources/uclibc-ng/include/utmp.h

## Purpose
Declares legacy utmp/wtmp user accounting interfaces and compatibility path macros.

## Important APIs/Data Structures
Imports `struct utmp and path constants from bits/utmp.h. Defines UTMP_FILE`, `UTMP_FILENAME`, `WTMP_FILE`, `and WTMP_FILENAME. Declares updwtmp`, `utmpname`, `getutent`, `setutent`, `endutent`, `getutid`, `getutline`, `and pututline; when __UCLIBC_HAS_LIBUTIL__ is enabled it also declares login_tty`, `login`, `logout`, `and logwtmp`.

## Control Flow
The header first pulls system-dependent layout from `bits/utmp.h`, then conditionally exposes libutil helpers. Reentrant utmp APIs are present but disabled with `#if 0`.

## Dependencies
Depends on `features.h`, `sys/types.h`, `and bits/utmp.h. Libutil declarations rely on libutil_hidden_proto` when enabled.

## Integration Points
This file is the public ABI for programs reading or writing utmp records. It also bridges libc and libutil when terminal login helper support is configured.

## Risks
The actual record layout and file paths are external to this file, so ABI correctness depends on `bits/utmp.h`. Non-reentrant functions likely use shared internal state; consumers need external synchronization if used concurrently.

## Test/Build Signals
Build tests should compile with and without `__UCLIBC_HAS_LIBUTIL__`. Runtime tests should cover `utmpname`, iteration reset/close, record lookup, and write behavior with temporary utmp-like files.
