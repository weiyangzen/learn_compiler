# Research: sources/uclibc-ng/libc/misc/time/time.c

## Purpose

`time.c` is uClibc-ng's multi-source implementation for much of the C/POSIX time surface. It contains calendar normalization, timezone parsing, formatting/parsing helpers, and selected syscall wrappers, with compile-time `L_*` macros choosing which functions are emitted into each object.

## Important APIs and Data Structures

Important APIs include `asctime`, `ctime`, `gmtime`, `localtime`, `mktime`, `timegm`, `strftime`, `strptime`, `time`, `tzset`, `utimes`, `and internal _time_mktime`, `_time_mktime_tzi`, `and _time_tzset. Important data structures include struct tm`, `time_t`, `rule_struct`, `global timezone state such as tzname`, `timezone`, `daylight`, `and optional timezone-file buffers. Wide-character builds remap CHAR_T and strftime names for wcsftime and wcsftime_l`.

## Control Flow

The file is organized as conditional implementation blocks. Time conversion normalizes `struct tm`, computes day counts and DST offsets, and stores normalized fields on success. Formatting walks the format string, expands locale/time fields, and handles `%z` and `%Z` using timezone data. `tzset` obtains `TZ` from the environment or optional `/etc/TZ`, parses standard/daylight names, offsets, and transition rules, and updates global timezone state under locks where configured.

## Dependencies

Dependencies include libc headers for time, locale, stdio, string, errno, fcntl, unistd, and uClibc internal helpers such as `bits/uClibc_uintmaxtostr.h and bits/uClibc_mutex.h. Optional behavior depends on __UCLIBC_HAS_TZ_FILE__`, `__UCLIBC_HAS_WCHAR__`, `__UCLIBC_HAS_XLOCALE__`, locale tables, and syscall availability.

## Integration Points

The file is included by many thin wrappers in `libc/misc/time`, so it is the integration point between exported time APIs and the uClibc-ng build's one-function-per-object style. It also feeds wide-character formatting wrappers and internal users that need `_time_mktime` or `_time_tzset`.

## Risks

Risks include subtle timezone and DST edge cases, reliance on assumed `struct tm` layout, global timezone state, and differences from glibc called out in comments. The parser deliberately lacks leap-second, era, alternate-digit, and tzfile support in some configurations. Thread-safety depends on the correct locking path and on callers using reentrant APIs where needed.

## Test and Build Signals

Build signals are successful compilation across configurations for timezone file support, wchar/xlocale, and old versus rt syscall paths. Test signals should include C/POSIX locale formatting, `TZ strings with and without DST rules`, `mktime normalization around DST boundaries`, `timegm`, `strptime`, `and wide wcsftime` output.
