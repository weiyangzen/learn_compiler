# Research: sources/newlib-cygwin/winsup/cygwin/glob_pattern_p.cc

## Purpose
Provides the non-POSIX `glob_pattern_p` helper that reports whether a string contains glob metacharacters. Some programs use it to decide whether to call `glob`.

## Important APIs/Data Structures
The only API is `extern "C" int glob_pattern_p(const char *pattern, int quote)`. It uses `strpbrk` to scan for `\`, `?`, `*`, `[`, and `]`; when `quote` is false it excludes backslash from the metacharacter set.

## Control Flow
The function scans forward to the next relevant character. If it finds a backslash in quoting mode, it skips the following character. Otherwise, any matched metacharacter returns true; exhausting the string returns false.

## Dependencies
The file only depends on `<string.h>` and C linkage. It does not call the main glob implementation.

## Integration Points
Callers can use this as a cheap preflight before `glob(3)`. It complements but does not share parsing state with `glob.cc`.

## Risks
The scan is intentionally shallow: it does not validate bracket syntax, locale, braces, or tilde expansion. A trailing backslash in quote mode advances past the terminator through normal pointer arithmetic, so behavior depends on the loop condition remaining safe.

## Test/Build Signals
Tests should cover literal strings, `*`, `?`, bracket characters, quoted metacharacters with `quote=1`, backslashes with `quote=0`, and empty strings. Build signal is a simple C++ compilation with C ABI export.
