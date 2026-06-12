# Research: sources/uclibc-ng/libc/string/generic/strnlen.c

## Purpose
This file provides the C implementation for `strnlen in the generic string area. In libc terms`, `strnlen` counts bytes before NUL but caps the result at a maximum length; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- C functions defined: `strnlen`.
- Exported/visibility symbols and aliases: `strnlen`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`, `stdlib.h`.
- Primary contract: `strnlen` counts bytes before NUL but caps the result at a maximum length.

## Control Flow
- The control flow is a compact libc primitive loop with setup, repeated byte/word operations, and an exit path that returns the API-mandated value. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `stdlib.h` include.
- preprocessor guard `__USE_GNU`.

## Integration Points
- Publishes or helps publish the libc `strnlen` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Availability is controlled by feature-test macros, so the public symbol only appears for the requested standards namespace.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.

## Test/Build Signals
- Source size signal: `161` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.
