# Research: sources/uclibc-ng/libc/misc/internals/__h_errno_location.c

## Purpose
`__h_errno_location.c` provides the address-returning accessor for resolver `h_errno` state.

## Important APIs/Data Structures
- `int weak_const_function *__h_errno_location(void)` returns `&h_errno`.
- Non-TLS builds undefine the `h_errno` macro and declare `extern int h_errno`.
- TLS builds rely on `<netdb.h>` and the TLS definition from `h_errno.c`.

## Control Flow
The function exposes the active `h_errno` storage location to libc and resolver code. Configuration determines whether `h_errno` is thread-local or global, but the accessor body always returns its address.

## Dependencies
- `<features.h>` for attributes and feature macros.
- `<netdb.h>` for `h_errno` declarations.
- The listed `h_errno.c` object for storage.
- Configuration symbol `__UCLIBC_HAS_TLS__`.

## Integration Points
- Used by network database APIs that report resolver-specific errors.
- Called by `__uClibc_main` to clear `h_errno` before application `main`.
- Mirrors the errno accessor pattern for ABI consistency.

## Risks
- If TLS and non-TLS definitions diverge, resolver errors can leak across threads or fail to link.
- The accessor must match `h_errno.c` aliases for thread and non-thread builds.
- Returning a pointer to macro-expanded state would be unsafe, hence the explicit macro undef in non-TLS mode.

## Test/Build Signals
- TLS builds should provide independent `h_errno` addresses by thread.
- Non-TLS builds should expose the global object and optional `_h_errno` alias.
- Startup should be able to zero the value through this accessor.
