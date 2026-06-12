# Research: sources/newlib-cygwin/newlib/libc/stdlib/putenv.c

## Purpose
Provides the non-reentrant public `putenv` wrapper for adding or replacing an environment variable from a `name=value` string.

## Important APIs/Data Structures
Exports `putenv(char *)` unless `_REENT_ONLY` is defined. It delegates to `_putenv_r(_REENT, str)`.

## Control Flow
The function has a single path: pass the global/current reentrancy structure and the caller's string to `_putenv_r`, returning that result.

## Dependencies
Includes `<stdlib.h>` and `<string.h>`, and relies on the reentrant implementation in `putenv_r.c`.

## Integration Points
Connects the public libc API to Newlib's reentrant environment mutation layer and ultimately to `_setenv_r`.

## Risks
Behavior is inherited from `_putenv_r`, including duplicate-and-parse semantics rather than storing the caller's string directly as some historical `putenv` implementations do.

## Test/Build Signals
Public symbol is omitted in `_REENT_ONLY` builds. Tests should cover valid `name=value`, missing `=`, replacement, and interaction with `getenv`.
