# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/utmpx.h
## Purpose
Defines XSI `utmpx` login accounting records and constants.

## Important APIs/Data Structures
The ABI is `struct utmpx`, exit status, timestamps, process type constants, and path/name constants aligned with utmp compatibility.
Notable symbols/macros detected in this file:
- `utmpx`
- `__exit_status`
- `timeval`
- `_PATH_UTMPX`
- `_PATH_WTMPX`
- `__UT_LINESIZE`
- `__UT_NAMESIZE`
- `__UT_HOSTSIZE`
- `EMPTY`
- `RUN_LVL`
- `BOOT_TIME`
- `NEW_TIME`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `bits/types.h`
- `sys/time.h`
- `bits/wordsize.h`
- `paths.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
