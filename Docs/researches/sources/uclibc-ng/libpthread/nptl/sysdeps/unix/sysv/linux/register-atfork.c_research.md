# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/register-atfork.c

## Purpose
Manages registration or removal of pthread atfork handlers in `register-atfork.c` using the shared handler list.

## Important APIs/Data Structures
Exposes/implements `fork_handler_alloc`, `void`, `__linkin_atfork`, `libc_freeres_fn`. Key macros/constants include `NHANDLER`. Important data structures include `struct fork_handler`, handler pools, `__fork_handlers`, reference counters, and `__fork_lock`.

## Control Flow
Registration locks `__fork_lock`, obtains a handler from a fixed pool or a newly allocated pool, fills handlers and DSO handle, atomically links it into `__fork_handlers`, then unlocks.

## Dependencies
Includes `<errno.h>`, `<stdlib.h>`, `<string.h>`, `<fork.h>`, `<atomic.h>`, `<tls.h>`. Defines or overrides `NHANDLER`.

## Integration Points
Feeds the shared `__fork_handlers` list used by the NPTL fork implementation and DSO unload cleanup.

## Risks
The handler list is concurrently read during fork and modified by registration/dlclose; refcount, futex wake, or atomic-link errors can deadlock fork or leave dangling DSO callbacks.

## Test/Build Signals
Runtime signals should cover handler order across fork, dlclose/unregister behavior, concurrent registration, no-MMU stubs, and child/parent return paths.
