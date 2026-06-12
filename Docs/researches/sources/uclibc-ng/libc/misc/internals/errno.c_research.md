# Research: sources/uclibc-ng/libc/misc/internals/errno.c

## Purpose
`errno.c` defines the actual `errno` storage object for TLS and non-TLS uClibc builds.

## Important APIs/Data Structures
- TLS builds define `__thread int errno attribute_tls_model_ie`.
- Non-TLS builds define global `int errno = 0` after undefining the macro.
- Threaded non-TLS builds create `strong_alias(errno,_errno)`.

## Control Flow
At compile time the file selects either thread-local or process-global errno storage. No runtime control flow exists; other code reaches this storage directly or through `__errno_location`.

## Dependencies
- `<features.h>` and `<errno.h>`.
- Configuration symbols `__UCLIBC_HAS_TLS__` and `__UCLIBC_HAS_THREADS__`.
- The listed `__errno_location.c` accessor.

## Integration Points
- Provides the canonical libc errno object.
- Supports ABI aliases expected by some threaded/non-TLS configurations.
- Used throughout the listed sources through `errno` and `__set_errno`.

## Risks
- TLS model choice must be supported by the target/linker.
- Non-TLS threaded builds share errno unless higher-level thread support redirects it.
- Alias definitions must match headers and ABI expectations.

## Test/Build Signals
- TLS builds should show a TLS `errno` symbol.
- Non-TLS builds should expose a zero-initialized global `errno and`, `with threads`, `_errno` alias.
- Setting errno in one thread should not affect another in TLS builds.
