# Research: sources/uclibc-ng/libc/string/csky/cskyv2/abiv2_strcpy.S

## Purpose
This file provides the `csky assembly implementation for strcpy. In libc terms`, `strcpy` copies a NUL-terminated source string including its terminator; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `Wstrcpy`.
- Local macros/constants: `Wstrcpy`.
- Preprocessor/assembler helper macros referenced include `Wstrcpy`, `libc_hidden_def`.
- Included interfaces: `endian.h`, `macro.S`.
- Primary contract: `strcpy` copies a NUL-terminated source string including its terminator.

## Control Flow
- The copy path transfers bytes or words until it copies the terminating NUL. The assembly exposes labels such as `Wstrcpy` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `endian.h` include.
- `macro.S` include.
- preprocessor guard `WANT_WIDE`.
- preprocessor guard `__CSKYBE__`.

## Integration Points
- Publishes or helps publish the libc `strcpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `csky`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `136` lines in the listed source file.
- Build signal is successful assembly for the `csky` target plus exported/hidden symbol resolution for `Wstrcpy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.
