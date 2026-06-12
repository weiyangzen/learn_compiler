# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/strncpy.S

## Purpose
`strncpy.S` implements the Xtensa machine version of `strncpy`. It copies at most `n` bytes from `src` to `dst`, stops at the first source NUL, pads the remaining destination bytes with zeros, and returns the original destination pointer.

## Important APIs/data structures
The exported API is `strncpy`. Inputs are `a2` for destination, `a3` for source, and `a4` for the byte count. The function preserves the return pointer in `a10`. It uses `MASK0` through `MASK3` from `xtensa-asm.h` for word zero detection and uses labels such as `.Lfill`, `.Laligned`, and `.Ldstunaligned` to separate copy and zero-fill paths.

## Control flow
The routine returns immediately when `n == 0`. It peels source bytes until the source is word-aligned, checking after every byte whether `n` was exhausted or a source NUL was encountered. When source and destination are aligned and enough count remains, it copies full words while testing for a zero byte. If a zero is found in a word, it stores only through that zero byte, adjusts the remaining count, and enters the zero-fill path. Unaligned destinations and short remaining counts use a byte loop that either finishes at count zero or jumps to the fill loop after a NUL.

## Dependencies
The file includes `xtensa-asm.h`, so it depends on Xtensa core ISA configuration, endian mask definitions, and leaf-function ABI macros. Conditional code uses `XCHAL_HAVE_LOOPS`, `XCHAL_HAVE_DENSITY`, `__XTENSA_EB__`, and `XTENSA_ESP32_PSRAM_CACHE_FIX`.

## Integration points
This is the Xtensa-specific libc backend for the standard `<string.h>` `strncpy` function. It is closely coupled with the other Xtensa string assembly files through shared byte-lane masks, ABI conventions, and ESP32 PSRAM store ordering workarounds.

## Risks
`strncpy` has subtle semantics: it does not necessarily NUL-terminate when the source length is at least `n`, but it must pad with zeros after an early NUL. Off-by-one errors around decrementing `a4`, partial-word NUL stores, or transition to `.Lfill` would change observable bytes. The optimized aligned path can read a full word from the source while at least five bytes remain, so invalid source ranges remain undefined behavior as in standard C.

## Test/build signals
Tests should cover `n == 0`, empty source, source shorter than `n` with padding, source exactly `n`, source longer than `n`, all source/destination alignments, and NUL in each word byte lane. Build signals are successful assembly across loop/non-loop, density/non-density, call0/windowed, big-endian/little-endian, and ESP32 PSRAM workaround configurations.
