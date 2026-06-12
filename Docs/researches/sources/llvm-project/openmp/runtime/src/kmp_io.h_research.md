# Research: sources/llvm-project/openmp/runtime/src/kmp_io.h

## Purpose
Declares the OpenMP runtime I/O interface used for diagnostics, debug output, and console cleanup. It is a small internal header that centralizes stream selection and exposes the bootstrap locks controlling stdio and console initialization.

## Important APIs/Data Structures
- `enum kmp_io { kmp_out = 0, kmp_err }` selects stdout-like or stderr-like output.
- `__kmp_stdio_lock` and `__kmp_console_lock` are externally visible bootstrap locks.
- `__kmp_vprintf`, `__kmp_printf`, `__kmp_printf_no_lock`, `__kmp_fprintf`, and `__kmp_close_console` are the declared I/O functions.

## Control Flow
The header has no runtime flow. Callers select either the locked convenience APIs (`__kmp_printf`, `__kmp_fprintf`), the lower-level `va_list` API (`__kmp_vprintf`), or the unlocked path (`__kmp_printf_no_lock`) for already-controlled diagnostic contexts.

## Dependencies
- Requires the including translation unit to know `kmp_bootstrap_lock_t` and `va_list` through surrounding runtime headers or prior includes.
- Implemented by `kmp_io.cpp`; behavior depends on platform macros from the runtime configuration.

## Integration Points
- Used by internationalization, lock debugging, and runtime tracing code that needs consistent output behavior.
- The lock declarations allow other runtime code to coordinate I/O serialization when composing larger output sequences.

## Risks
- Because this header does not include the lock or stdarg definitions itself, include ordering matters in translation units.
- Misusing `__kmp_printf_no_lock` can interleave diagnostics.
- Adding new stream values requires coordinated implementation changes in `kmp_io.cpp`.

## Test/Build Signals
- Compilation of users validates include ordering and function signatures.
- Runtime tests should observe correct stream routing and serialization when many OpenMP threads emit diagnostics concurrently.
