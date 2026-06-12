# Research: sources/musl/crt/crti.c

## Purpose
This C runtime source participates in process startup object construction. It selects the startup mode, declares weak init/fini hooks, and connects architecture entry code to musl's common `__libc_start_main` path.

## Important APIs/Data Structures
- The file is primarily declarative or shell/assembly glue; no C-level API declarations were detected by the local scan.

## Control Flow
- Startup object control flow begins at the architecture `_start` symbol, then passes argc/argv and hook pointers into common libc startup code.
- Weak `_init` and `_fini` references allow link-time presence or absence of init/fini sections without changing the common path.
- For Scrt/rcrt variants, compile-time macros select PIE or static-PIE relocation behavior before entering the shared startup implementation.

## Dependencies
- No direct `#include` dependencies are visible in this file.

## Integration Points
- Compiled into CRT objects (`crt1`, `Scrt1`, `rcrt1`, `crti`, or `crtn`) that the compiler driver or build system links before/after user objects.

## Risks
- Startup code runs before normal libc initialization, so invalid stack assumptions, missing weak hooks, or section-order mistakes cause immediate process failure.

## Test/Build Signals
- Build signal: verify the corresponding CRT object is produced and linked in the expected order.
- Runtime signal: execute trivial dynamic, static, PIE, and constructor/destructor programs for affected architectures.
