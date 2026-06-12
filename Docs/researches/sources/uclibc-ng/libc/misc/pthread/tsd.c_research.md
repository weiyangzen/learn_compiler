# Research: sources/uclibc-ng/libc/misc/pthread/tsd.c

## Purpose
`tsd.c` provides a libc-owned TLS slot for dynamic-loader error state used by libpthread integration.

## Important APIs/Data Structures
- `void **__libc_dl_error_tsd(void)` returns the address of a static thread-local pointer.
- `static __thread void *__tsd_data attribute_tls_model_ie` is the per-thread storage.
- The function is marked `const` because the address for a given thread is stable from the caller perspective.

## Control Flow
The function returns `&__tsd_data`. There is no branching; the build system ensures it is only included in shared TLS-enabled configurations.

## Dependencies
- `<features.h>` for TLS model attributes.
- TLS support selected by `UCLIBC_HAS_TLS` in the pthread make rules.
- libpthread/dynamic-loader code that stores `_dl_error_catch_tsd` pointers.

## Integration Points
- Allows libpthread to use libc-provided TLS for dynamic-loader error catching without carrying a TLS segment only for this pointer.
- Participates in shared libc builds through `tsd.os`.
- Provides a stable function symbol for loader/thread glue.

## Risks
- Compiling this object without TLS support would be invalid because it uses `__thread`.
- The storage lifetime is per-thread; callers must not share returned addresses across threads.
- Changing TLS model can affect early dynamic-loader access.

## Test/Build Signals
- TLS-enabled shared builds should include `tsd.os`.
- Tests should verify different threads receive distinct storage addresses/values.
- Non-TLS builds should omit this object entirely.
