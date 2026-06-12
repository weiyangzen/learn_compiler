# Research: sources/nasm/autoconf/m4/pa_endian.m4

## Purpose
Detects target endian orientation and available byte-order conversion functions or substitutes.

## Important APIs/data structures
Defines `PA_ENDIAN`. Emits `WORDS_BIGENDIAN` or `WORDS_LITTLEENDIAN` templates and probes functions such as `htole16`, `htobe32`, built-in byte swaps, platform byte-swap functions, and network-byte-order helpers.

## Control flow
Runs `AC_C_BIGENDIAN`, checks `stdbit.h`, then branches based on endian result to prefer no-op/native helpers or find conversion fallbacks with `PA_HAVE_FUNC`/`PA_FIND_FUNC`.

## Dependencies
Depends on Autoconf endian checks plus `PA_HAVE_FUNC` and `PA_FIND_FUNC`.

## Integration points
Called by `configure.ac`; generated defines drive endian conversion wrappers in NASM portability code.

## Risks
Cross-compilation endian detection can be difficult. A typo-like fallback in the `htobe32` search references `__cpu_to_le32`, which should be watched when validating big-endian paths.

## Test/build signals
Config headers should define exactly the correct endian macro and available conversion helpers. Big- and little-endian build targets need coverage.
