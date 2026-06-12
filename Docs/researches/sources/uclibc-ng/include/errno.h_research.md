# Research: sources/uclibc-ng/include/errno.h

## Purpose
`errno.h` exposes ISO/POSIX error number definitions and the `errno` access contract for uClibc-ng. It also provides GNU compatibility names for program invocation and `error_t`.

## Important APIs/data structures
The header declares or maps `errno`, `imports error constants from <bits/errno.h>`, `defines error_t as int for GNU-compatible use`, `and conditionally exposes program_invocation_name and program_invocation_short_name. For libc builds it also exposes __progname`, `__progname_full`, `_dl_errno for the runtime loader`, `TLS-backed errno`, `and __set_errno(val)`.

## Control flow
The preprocessor supports a partial include mode via `__need_Emath`, allowing only math error constants such as `EDOM` and `ERANGE`. In normal mode it includes `<features.h>`, opens C declarations, imports `<bits/errno.h>`, then conditionally decides whether `errno` is an external object, a macro, a TLS variable, or the dynamic loader error slot.

## Dependencies
Dependencies are `<features.h> and target/system-specific <bits/errno.h>. Internal branches depend on uClibc configuration macros such as __UCLIBC_HAS_TLS__`, `__UCLIBC_HAS___PROGNAME__`, `and __UCLIBC_HAS_PROGRAM_INVOCATION_NAME__`.

## Integration points
All libc interfaces that report errors through `errno` depend on this header. It integrates with TLS setup, dynamic loader code, startup program-name initialization, and GNU-compatible callers using `error_t`.

## Risks
The `errno` macro/variable split is fragile: changing it can break thread safety or loader isolation. Partial include mode must not leak full declarations. GNU program invocation symbols are configuration-gated and should not be assumed present unless feature macros enable them.

## Test/build signals
Compile tests should include `<errno.h> in normal mode`, `__need_Emath mode`, `C++`, `_LIBC`, `and TLS configurations. Runtime tests should verify per-thread errno` isolation, loader-specific errno if applicable, and visibility of GNU symbols only under the intended feature gates.
