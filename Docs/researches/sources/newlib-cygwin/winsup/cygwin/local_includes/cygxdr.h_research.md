# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygxdr.h

## Purpose

`cygxdr.h` declares Cygwin-specific warning/printf hooks for XDR-related code. It lets code install a `vprintf`-style callback and exposes a warning helper that accepts a `va_list`.

## Important APIs and Data Structures

- `xdr_vprintf_t` is a function pointer type taking a format string and `va_list`.
- `xdr_set_vprintf()` installs a new XDR print callback and returns the previous callback.
- `cygxdr_vwarnx()` emits a warning message from a format string and `va_list`.

## Control Flow

XDR consumers can call `xdr_set_vprintf()` to override diagnostic output. Later warning paths pass a `va_list` into `cygxdr_vwarnx()`, which delegates to the active callback or default output implementation.

## Dependencies

The header depends on C linkage and the standard `va_list` type from the including context.

## Integration Points

It integrates XDR code with Cygwin's diagnostic output conventions without hard-wiring a specific printf sink into all callers.

## Risks

Callback installation is global, so callers must consider thread safety and restoration of previous callbacks. Format string and `va_list` lifetime rules must be followed exactly. Missing `va_list` declarations in includers would break compilation.

## Test and Build Signals

Build signals include successful C linkage inclusion by XDR users. Runtime signals include custom diagnostic callbacks receiving expected messages, default warning output still working, and no crashes from reused or invalid `va_list` objects.
