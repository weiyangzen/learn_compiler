# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/strcpy.S

## Purpose
`strcpy.S` provides the Xtensa machine implementation of the ANSI C `strcpy` routine. It copies a NUL-terminated byte string from `src` in `a3` to `dst` in `a2`, returns the original destination pointer, and optimizes the common aligned case with word loads/stores and byte-zero detection masks.

## Important APIs/data structures
The public API is the global assembly symbol `strcpy`. The routine uses the Xtensa ABI argument registers `a2` and `a3`, preserves the return value in `a10`, and depends on the `leaf_entry`/`leaf_return` macros from `xtensa-asm.h`. Constants `MASK0` through `MASK3` identify which byte lane in a loaded word contains a zero byte, with endian-specific values supplied by the shared Xtensa assembly header.

## Control flow
The function first peels one or two bytes when the source pointer is not word-aligned. Once the source is aligned, it checks destination alignment. If both source and destination are word-aligned, it loops over 32-bit words, checking each byte lane for NUL and storing full words until a terminating byte is found. If the terminating byte falls in byte 0, 1, or 2, the tail labels store only the bytes through the terminator; if it falls in byte 3, the prior word store is complete. Unaligned destinations use a byte-at-a-time loop. Builds with `XCHAL_HAVE_LOOPS` use Xtensa hardware loop instructions; other builds use explicit branches.

## Dependencies
The file includes `xtensa-asm.h`, which in turn depends on `<xtensa/config/core-isa.h>` for `XCHAL_HAVE_WINDOWED`, `XCHAL_HAVE_LOOPS`, `XCHAL_HAVE_DENSITY`, and endian capability macros. It also has conditional code for `__XTENSA_EB__` and `XTENSA_ESP32_PSRAM_CACHE_FIX`.

## Integration points
`strcpy` is linked into Newlib's Xtensa machine libc and overrides the generic C implementation for Xtensa targets. Its ABI contract must match `<string.h>` callers and the Xtensa calling convention. The ESP32 PSRAM workaround paths integrate with platform builds that require memory barriers or rewritten stores after PSRAM writes.

## Risks
The implementation assumes C `strcpy` semantics: destination storage is large enough and source/destination overlap is not supported. Word-at-a-time loads can read beyond the terminating byte inside the same accessible word, so page-boundary or MMIO-like strings require the same assumptions as other optimized libc string routines. Endian lane handling and partial-word tail stores are correctness-sensitive, and the unaligned-destination path is intentionally simple rather than fully optimized.

## Test/build signals
Build signals include successful assembly for call0 and windowed Xtensa ABIs, loop and non-loop cores, big- and little-endian configurations, and ESP32 PSRAM workaround builds. Runtime tests should cover source alignments 0-3, destination alignments 0-3, empty strings, one-, two-, three-, and four-byte strings, and terminators in every byte lane while verifying that the returned pointer is the original destination.
