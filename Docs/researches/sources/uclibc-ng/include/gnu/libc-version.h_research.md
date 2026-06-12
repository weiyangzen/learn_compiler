# Research: sources/uclibc-ng/include/gnu/libc-version.h

## Purpose
`gnu/libc-version.h` declares GNU-compatible functions that report the running C library release state and version string.

## Important APIs/data structures
The APIs are `gnu_get_libc_release(void)` and `gnu_get_libc_version(void)`, both returning `const char *` and marked `__THROW`. No data structures are declared.

## Control flow
The header only declares functions. At runtime, callers can query release metadata first, then version metadata, typically for diagnostics, configure checks, or compatibility logs.

## Dependencies
It includes `<features.h> for __BEGIN_DECLS`, `__END_DECLS`, `and __THROW`. The implementation depends on configured libc version strings, not visible in this header.

## Integration points
Programs that expect glibc-compatible version probes include this file. In uClibc-ng this supports source compatibility with code that checks for GNU libc version APIs even though the underlying library is uClibc.

## Risks
Callers may interpret the returned strings as glibc semantics, while uClibc compatibility may be partial. The header name is GNU-specific, so exported behavior should be stable for configure scripts.

## Test/build signals
Compile tests should include this header in C and C++ and call both functions. Runtime tests should confirm non-null stable strings and verify they match the configured uClibc-ng release/version policy.
