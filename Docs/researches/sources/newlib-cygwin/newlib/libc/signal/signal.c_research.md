# Research: sources/newlib-cygwin/newlib/libc/signal/signal.c

## Purpose
Implements newlib simulated signal handler registration, dispatch, and reentrant signal APIs for embedded targets.

## Important APIs/Data Structures
`_init_signal_r`, `_signal_r`, `_raise_r`, `__sigtramp_r`, public `raise`, `signal`, `_init_signal`, `__sigtramp`, `_REENT_SIG_FUNC`, and optional thread-local `_tls_sig_func`.

## Control Flow
Initialization lazily allocates an `NSIG` handler table and fills it with `SIG_DFL`. `_signal_r` validates the signal and installs a handler. `_raise_r` validates the signal, dispatches default actions through `_kill_r`, ignores `SIG_IGN`, rejects `SIG_ERR`, or resets and invokes a user handler. `__sigtramp_r` reports how a low-level signal should be handled and invokes user handlers similarly. Public wrappers use `_REENT` unless `_REENT_ONLY` suppresses them.

## Dependencies
`errno.h`, `signal.h`, `stdlib.h`, `reent.h`, `_syslist.h`, `_kill_r`, `_getpid_r`, and `_malloc_r`.

## Integration Points
Central signal implementation for libc when `SIGNAL_PROVIDED` is absent; uses reentrant syscall wrappers from `signalr.c`.

## Risks
Handlers are reset to default before invocation, matching simple signal semantics. Allocation failure prevents installing handlers. Concurrent signal table mutation lacks explicit locking in this file.

## Test/Build Signals
Build signals include `HAVE_SIGNAL_DIR`, `SIGNAL_PROVIDED`, `_REENT_ONLY`, and `_REENT_THREAD_LOCAL`. Tests should cover invalid signals, default/ignore/custom handlers, handler reset, allocation failure, and public vs reentrant wrappers.
