# Research: sources/newlib-cygwin/winsup/cygwin/tzcode/tz_posixrules.h

## Purpose
This header embeds a binary `posixrules` TZif file as a static byte array for Cygwin tzcode. It preserves historical/default DST rules even when an external `posixrules` zoneinfo file is unavailable.

## Important APIs/data structures
- Defines `static NO_COPY unsigned char _posixrules_data[]`.
- The data begins with TZif magic bytes and includes transition tables, type records, abbreviations, and a trailing POSIX rule string equivalent to `EST5EDT,M3.2.0,M11.1.0`.
- The file comment records that the data was generated from `/usr/share/zoneinfo/posixrules` in Cygwin tzdata `2020a-1`.

## Control flow
- No executable control flow is present. The included tzcode can consume the byte array when it needs fallback `TZDEFRULES` data.

## Dependencies
- Requires `NO_COPY` to be defined by the including Cygwin environment.
- The binary layout depends on the TZif format described by `tzfile.h`.

## Integration points
- Included by `localtime_wrapper.c` before the patched localtime implementation.
- Supports Cygwin's historical `posixrules` handling mentioned by the wrapper comments and used by POSIX TZ parsing fallback behavior.

## Risks
- Embedded tzdata can become stale relative to installed tzdata packages or current daylight-saving rules.
- As a generated numeric blob, it is hard to review manually and easy to corrupt with formatting edits.
- Consumers must know the exact size and TZif structure from the array definition; there is no typed wrapper around it in this file.

## Test/build signals
- Build should verify `NO_COPY` is defined before inclusion and the byte array has internal linkage.
- Tests should parse fallback `posixrules` data, verify the trailing POSIX rule string, and compare default DST transition behavior against the intended Cygwin tzdata 2020a baseline.
