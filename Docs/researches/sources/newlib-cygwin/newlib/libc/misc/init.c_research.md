# Research: sources/newlib-cygwin/newlib/libc/misc/init.c

## Purpose
`init.c` implements `__libc_init_array`, the Newlib routine that runs ELF preinit and init callbacks during program startup when init/fini array support is enabled.

## Important APIs/data structures
The public internal symbol is `__libc_init_array`. It uses weak linker-provided arrays `__preinit_array_start`, `__preinit_array_end`, `__init_array_start`, and `__init_array_end`. When `_HAVE_INIT_FINI` is defined, it also calls legacy `_init`.

## Control flow
Under `_HAVE_INITFINI_ARRAY`, the function iterates forward over preinit array entries, optionally calls `_init`, and then iterates forward over init array entries. The callback count is computed by subtracting linker boundary symbols.

## Dependencies
The file includes `<sys/types.h>` for `size_t`. Correct behavior depends on linker script section symbols, target crt startup code calling `__libc_init_array`, and any legacy `_init` implementation being valid when configured.

## Integration points
This routine is a core C runtime startup hook for ELF targets and complements `fini.c`. It enables C++ global constructors and other init-array users before `main` runs.

## Risks
Startup order matters: preinit must precede legacy `_init`, which must precede init array callbacks. Missing or misordered linker symbols can cause constructors to be skipped. If startup code fails to call this routine, global constructors will not run.

## Test/build signals
Runtime tests should register multiple preinit and init callbacks and verify order. C++ constructor tests are strong integration signals. Build signals include successful linking on targets with `_HAVE_INITFINI_ARRAY` and absence of this symbol where the feature is disabled.
