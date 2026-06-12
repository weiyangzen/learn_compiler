# Research: sources/valgrind/drd/drd_libstdcxx_intercepts.c

## Purpose
`drd_libstdcxx_intercepts.c` models libstdc++/C++ ABI guard variables used for thread-safe initialization of function-local statics. It wraps guard acquire, release, and abort functions and reports them to DRD as mutex operations.

## Important APIs/Data Structures
The file wraps `__cxa_guard_acquire`, `__cxa_guard_release`, and `__cxa_guard_abort` through `VG_WRAP_FUNCTION_ZZ` and the `LIBSTDCXX_FUNC` macro. It emits `VG_USERREQ_DRD_PRE_MUTEX_LOCK`, `VG_USERREQ_DRD_POST_MUTEX_LOCK`, `VG_USERREQ_DRD_PRE_MUTEX_UNLOCK`, and `VG_USERREQ_DRD_POST_MUTEX_UNLOCK` with `mutex_type_cxa_guard`.

## Control Flow
The acquire wrapper sends a pre-lock request, calls the original guard acquire function, then sends a post-lock request. If the original returns zero, meaning initialization is already complete and the guard was not retained, it immediately emits unlock requests. Release and abort wrappers emit pre-unlock, call the original, and emit post-unlock.

## Dependencies
It depends on `drd_basics.h`, `drd_clientreq.h`, and Valgrind redirection support. The wrapper symbol names are tied to libstdc++ and C++ ABI mangling.

## Integration Points
`drd_clientreq.c` decodes the mutex requests and routes them to `drd_mutex.c`. The resulting mutex object uses the common client-object registry and can show up in lock/race diagnostics.

## Risks
Inlining is forced because extra stack frames would change regression-test output. Symbol variants must cover the libstdc++ ABI names in use. The return-value behavior of `__cxa_guard_acquire` is critical for deciding whether to model an immediate unlock.

## Test/Build Signals
C++ tests with function-local statics should produce no false races around initialization and should keep expected stack traces stable. Build coverage validates the wrapped symbol names for supported libstdc++ variants.
