# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/utmp.h
## Purpose
Defines legacy login accounting records for utmp/wtmp APIs.

## Important APIs/Data Structures
Important data are `struct utmp`, exit-status/user/line/host fields, record-type constants such as `USER_PROCESS`, and path macros.
Notable symbols/macros detected in this file:
- `utmp`
- `lastlog`
- `exit_status`
- `timeval`
- `UT_LINESIZE`
- `UT_NAMESIZE`
- `UT_HOSTSIZE`
- `ut_name`
- `ut_time`
- `ut_xtime`
- `ut_addr`
- `EMPTY`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `paths.h`
- `sys/time.h`
- `sys/types.h`
- `bits/wordsize.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
