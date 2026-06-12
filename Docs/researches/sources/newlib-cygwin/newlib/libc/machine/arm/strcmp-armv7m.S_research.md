# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-armv7m.S

## Purpose
Implements an optimized Thumb-2/M-profile `strcmp` for ARMv7-M-style targets, balancing Cortex-M instruction availability with libc string performance.

## Important APIs/Data Structures
Exports `strcmp` and uses Thumb function/unwind macros. Important data are loaded words, byte-lane zero/difference syndromes, and endian-aware shifts used to isolate the first differing byte.

## Control Flow
The routine checks alignment, uses word-at-a-time comparison for aligned or mutually alignable pointers, and falls back to shifted or bytewise handling for unaligned inputs. Once a word contains a NUL or mismatch, it identifies the decisive byte and returns the unsigned-byte difference.

## Dependencies
Depends on Thumb-2 syntax, M-profile architecture settings, `arm_asm.h`-style prologue/epilogue helpers, endian macros, and byte-parallel instructions available on the selected M-profile core.

## Integration Points
Selected by `strcmp.S` for Thumb-2 M-profile speed builds. It supplies the same public `strcmp` ABI as generic newlib but is tuned for embedded ARM microcontrollers.

## Risks
The most important risks are using instructions not available on a configured M-profile variant, unaligned access behavior differences, unwind metadata drift, and final-byte extraction when the first terminator and first mismatch are in different byte lanes.

## Test/Build Signals
Build signals are architecture-specific assembly success for ARMv7-M/compatible targets. Runtime signals should compare against generic `strcmp` for aligned, unaligned, equal, prefix, high-bit, and NUL-at-each-lane cases.
