# Research: sources/nasm/config/watcom.h

## Purpose
Supplies hand-written configuration defines for OpenWatcom builds instead of using generated Autoconf configuration.

## Important APIs/data structures
Defines availability macros for declarations, headers, string functions, file APIs, `stdint`/`stdbool`, `uintptr_t`, `restrict`, and `inline`. Some features are conditional on `__WATCOMC__` version and `__LINUX__`.

## Control flow
Preprocessor conditionals select Linux-specific I/O behavior, newer OpenWatcom C library features, and `restrict` support by compiler version.

## Dependencies
Consumed by NASM portability headers and standard-library fallback selection. Comments indicate it was derived from `openwcom.mak` and still needs validation.

## Integration points
Allows OpenWatcom builds to share NASM source with Autoconf and MSVC builds while bypassing configure-time probes.

## Risks
The file explicitly notes validation debt. Incorrect feature macros can select unavailable functions or skip needed fallbacks.

## Test/build signals
Compile and smoke tests under relevant OpenWatcom versions are required, especially for `strlcpy`, case-insensitive compares, truncation APIs, and Linux vs non-Linux file handling.
