# Research: sources/newlib-cygwin/winsup/cygwin/cygxdr.cc

## Purpose

`cygxdr.cc` supplies Cygwin's warning printer for XDR routines, matching glibc-style stderr diagnostics.

## Important APIs/Data Structures

- `cygxdr_vwarnx(const char *fmt, va_list ap)` prints a formatted warning.
- It uses `fputs` and `vfprintf` on `stderr`.

## Control Flow

The function writes the fixed prefix `xdr-routines: `, prints the caller-provided formatted message with the supplied `va_list`, and appends a newline.

## Dependencies

- `winsup.h` for Cygwin runtime declarations.
- `<stdarg.h>` and `<stdio.h>` for variadic formatting and `stderr`.
- `cygxdr.h` for the function declaration.

## Integration Points

- `dcrt0.cc` installs this function with `xdr_set_vprintf` during startup.
- XDR code can report warnings without knowing Cygwin startup or stderr details.

## Risks

- The function assumes `stderr` is initialized when XDR warnings are emitted.
- It does no locking beyond stdio's normal behavior.

## Test/Build Signals

- Startup tests can confirm `xdr_set_vprintf(&cygxdr_vwarnx)` is called.
- Unit tests can invoke XDR warning paths and verify the stderr prefix and newline.
