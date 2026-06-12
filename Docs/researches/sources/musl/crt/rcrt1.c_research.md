# Research: sources/musl/crt/rcrt1.c

## Purpose
This C runtime source participates in process startup object construction. It selects the startup mode, declares weak init/fini hooks, and connects architecture entry code to musl's common `__libc_start_main` path.

## Important APIs/Data Structures
- Includes: `../ldso/dlstart.c`.
- Macros/constants: `START`, `_dlstart_c`.
- Functions or prototypes: `main`, `_init`, `_fini`, `__libc_start_main`, `__dls2`.

## Control Flow
- Startup object control flow begins at the architecture `_start` symbol, then passes argc/argv and hook pointers into common libc startup code.
- Weak `_init` and `_fini` references allow link-time presence or absence of init/fini sections without changing the common path.
- For Scrt/rcrt variants, compile-time macros select PIE or static-PIE relocation behavior before entering the shared startup implementation.

## Dependencies
- Direct include dependencies are `../ldso/dlstart.c`.

## Integration Points
- Compiled into CRT objects (`crt1`, `Scrt1`, `rcrt1`, `crti`, or `crtn`) that the compiler driver or build system links before/after user objects.

## Risks
- Startup code runs before normal libc initialization, so invalid stack assumptions, missing weak hooks, or section-order mistakes cause immediate process failure.

## Additional Notes
- The local scan found 2 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `main`, `_init`, `_fini`, `__libc_start_main`, `__dls2`, which are the main review anchors.

## Test/Build Signals
- Build signal: verify the corresponding CRT object is produced and linked in the expected order.
- Runtime signal: execute trivial dynamic, static, PIE, and constructor/destructor programs for affected architectures.
