# Research: sources/uclibc-ng/libc/string/avr32/strlen.S

## Purpose
This file provides the `avr32 assembly implementation for strlen. In libc terms`, `strlen` counts bytes before the first NUL terminator; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `strlen`.
- Local macros/constants: `str`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`, `str`.
- Included interfaces: `features.h`.
- Primary contract: `strlen` counts bytes before the first NUL terminator.

## Control Flow
- The loop advances through bytes or aligned words until it detects a NUL byte, then returns the distance from the original pointer. The assembly exposes labels such as `strlen`, `.Lunaligned_str` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.

## Integration Points
- Publishes or helps publish the libc `strlen` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `62` lines in the listed source file.
- Build signal is successful assembly for the `avr32` target plus exported/hidden symbol resolution for `strlen`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.
