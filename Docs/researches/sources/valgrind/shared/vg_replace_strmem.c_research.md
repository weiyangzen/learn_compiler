# Research: sources/valgrind/shared/vg_replace_strmem.c

## Purpose
This file defines Valgrind replacement implementations for libc string, memory, and selected wide-character routines so Valgrind can run simpler, instrumentable versions on the simulated CPU, detect overlap misuse, track copy sizes, and avoid optimized libc routines that overread or confuse tools.

## Important APIs/Data Structures
The central APIs are macro-generated replacements using `VG_REPLACE_FUNCTION_EZU` and `VG_REPLACE_FUNCTION_EZZ` with behavioural-equivalence tags. Important helpers/macros include `is_overlap`, Linux-only `my_exit`, `RECORD_OVERLAP_ERROR`, `RECORD_COPY`, `FOR_COPY`, and `VALGRIND_CHECK_VALUE_IS_DEFINED`. Replacement families cover `strchr`, `strlen`, `strcpy`, `memcpy`, `memmove`, `memcmp`, `memset`, `_chk` fortified variants, substring/span functions, and wide-character functions.

## Control Flow
The file first defines overlap and tool-hook helpers, then declares one macro per libc routine family. Each macro emits a concrete replacement function and the following OS-specific blocks instantiate that replacement for sonames and symbol variants on Linux, FreeBSD, Darwin, and Solaris. Copying routines perform simple byte or word loops, call copy/overlap hooks where configured, and choose forward/backward movement for memmove-style semantics.

## Dependencies
Depends on Valgrind public tool headers for basic types, redirection, client requests, and tool interfaces. It also depends heavily on platform macros such as `VGO_linux`, `VGP_amd64_linux`, `VG_Z_LIBC_SONAME`, and loader soname constants supplied by the Valgrind build.

## Integration Points
This is consumed by Valgrind preload/replacement infrastructure and by tools that define `RECORD_OVERLAP_ERROR` or `RECORD_COPY` before inclusion/compilation. It integrates with libc symbol interception, dynamic loader redirections, Memcheck/Helgrind/DRD behavior, and platform-specific symbol-version quirks.

## Risks
Correctness risks are high because replacements must match libc edge cases while remaining instrumentation-friendly. Symbol coverage can go stale as libc adds optimized aliases. Overlap checks after string copying may observe already-mutated state. Platform-specific branches can accidentally change stack traces or miss loader symbols. Fortified `_chk` replacements must preserve abort behavior closely enough for diagnostics.

## Test/Build Signals
Build signals come from compiling Valgrind for each supported OS/architecture and from regression tests that exercise intercepted libc calls. Runtime signals include expected overlap diagnostics, absence of false positives from SIMD overreads, and stable stack traces in tests that rely on these redirections.
