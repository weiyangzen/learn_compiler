# Research: sources/uclibc-ng/libpthread/linuxthreads/attr.c

## Purpose
- Implements LinuxThreads pthread attribute initialization, destruction, getters, setters, and stack/guard-size helpers.
- The file owns validation and defaulting for `pthread_attr_t` before thread creation consumes it.

## Important APIs/Data Structures
- Public/internal symbols observed: `libpthread_hidden_proto`, `__pthread_attr_init_2_0`, `strong_alias`, `libpthread_hidden_def`, `weak_alias`, `pthread_attr_init`, `__pthread_attr_init_2_1`, `pthread_attr_destroy`, `pthread_attr_setdetachstate`, `pthread_attr_getdetachstate`, `pthread_attr_setschedparam`, `pthread_attr_getschedparam`, `pthread_attr_setschedpolicy`, `pthread_attr_getschedpolicy`, `pthread_attr_setinheritsched`, `pthread_attr_getinheritsched`, `pthread_attr_setscope`, `pthread_attr_getscope`, `__pthread_attr_setguardsize`, `pthread_attr_setguardsize`, `__pthread_attr_getguardsize`, `pthread_attr_getguardsize`, `__pthread_attr_setstackaddr`, `pthread_attr_setstackaddr`, `__pthread_attr_getstackaddr`, `pthread_attr_getstackaddr`, `__pthread_attr_setstacksize`, `pthread_attr_setstacksize`, `__pthread_attr_getstacksize`, `pthread_attr_getstacksize`.
- Included headers: `<errno.h>`, `<string.h>`, `<unistd.h>`, `<sys/param.h>`, `"pthread.h"`, `"internals.h"`.
- Important structs mentioned: `sched_param`.
- Important macros include: `__sched_get_priority_max`, `__sched_get_priority_min`.

## Control Flow
- `pthread_attr_init` fills detach state, scheduling policy, scheduling parameters, scope, guard size, stack address, and stack size defaults.
- Setter functions validate enum ranges or priority bounds, then update the relevant `pthread_attr_t` field; getter functions copy the stored field out.
- Weak aliases expose GNU/POSIX stack and guard helpers while keeping internal implementation names available.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Changing defaults affects every created thread and may break ABI expectations for stack and guard sizes.
- Priority validation depends on scheduler min/max APIs and the currently selected policy.
- Stack and guard calculations are page-size dependent and need boundary tests around `PTHREAD_STACK_MIN`.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Symbol alias and hidden-definition coverage should be checked by linking libpthread users against both static and shared variants.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
