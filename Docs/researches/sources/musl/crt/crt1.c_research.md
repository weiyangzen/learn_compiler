# Research: sources/musl/crt/crt1.c

## Purpose
This C runtime source participates in process startup object construction. It selects the startup mode, declares weak init/fini hooks, and connects architecture entry code to musl's common `__libc_start_main` path.

## Important APIs/Data Structures
- Includes: `features.h`, `libc.h`, `crt_arch.h`.
- Macros/constants: `START`.
- Functions or prototypes: `main`, `_init`, `_fini`, `__libc_start_main`, `_start_c`.

## Control Flow
- Startup object control flow begins at the architecture `_start` symbol, then passes argc/argv and hook pointers into common libc startup code.
- Weak `_init` and `_fini` references allow link-time presence or absence of init/fini sections without changing the common path.
- For Scrt/rcrt variants, compile-time macros select PIE or static-PIE relocation behavior before entering the shared startup implementation.

## Dependencies
- Direct include dependencies are `features.h`, `libc.h`, `crt_arch.h`.

## Integration Points
- Compiled into CRT objects (`crt1`, `Scrt1`, `rcrt1`, `crti`, or `crtn`) that the compiler driver or build system links before/after user objects.

## Risks
- Startup code runs before normal libc initialization, so invalid stack assumptions, missing weak hooks, or section-order mistakes cause immediate process failure.

## Additional Notes
- The local scan found 1 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `main`, `_init`, `_fini`, `__libc_start_main`, `_start_c`, which are the main review anchors.

## Test/Build Signals
- Build signal: verify the corresponding CRT object is produced and linked in the expected order.
- Runtime signal: execute trivial dynamic, static, PIE, and constructor/destructor programs for affected architectures.
