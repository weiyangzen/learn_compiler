# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/unregister-atfork.c

## Purpose
Manages registration or removal of pthread atfork handlers in `unregister-atfork.c` using the shared handler list.

## Important APIs/Data Structures
Exposes/implements `__unregister_atfork`. Important data structures include `struct fork_handler`, handler pools, `__fork_handlers`, reference counters, and `__fork_lock`.

## Control Flow
Unregistration first probes for matching DSO entries, takes `__fork_lock`, unlinks matching nodes while preserving reader visibility, then marks deleted handlers and waits for reference counters to drain via futex.

## Dependencies
Includes `<errno.h>`, `<stdlib.h>`, `<fork.h>`, `<atomic.h>`, `<tls.h>`.

## Integration Points
Feeds the shared `__fork_handlers` list used by the NPTL fork implementation and DSO unload cleanup.

## Risks
The handler list is concurrently read during fork and modified by registration/dlclose; refcount, futex wake, or atomic-link errors can deadlock fork or leave dangling DSO callbacks.

## Test/Build Signals
Runtime signals should cover handler order across fork, dlclose/unregister behavior, concurrent registration, no-MMU stubs, and child/parent return paths.
