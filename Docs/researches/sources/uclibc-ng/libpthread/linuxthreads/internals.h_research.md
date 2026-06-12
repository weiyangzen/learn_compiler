# Research: sources/uclibc-ng/libpthread/linuxthreads/internals.h

## Purpose
- Defines the central LinuxThreads internal ABI: thread descriptors, handles, manager requests, cancellation extrication interfaces, thread-specific data layout, and shared global declarations.
- Most linuxthreads C files include this header, so it is the coordination point for clone-based pthread runtime state.

## Important APIs/Data Structures
- Public/internal symbols observed: `thread_handle`, `invalid_handle`, `thread_self`.
- Included headers: `<bits/libc-tsd.h> /* for _LIBC_TSD_KEY_N */`, `<limits.h>`, `<setjmp.h>`, `<signal.h>`, `<unistd.h>`, `<bits/stackinfo.h>`, `<sys/types.h>`, `<sys/wait.h>`, `"pt-machine.h"`, `"semaphore.h"`, `"../linuxthreads_db/thread_dbP.h"`, `<bits/uClibc_locale.h>`.
- Important structs mentioned: `_pthread_cleanup_buffer`, `_pthread_descr_struct`, `_pthread_extricate_struct`, `_pthread_fastlock`, `_pthread_rwlock_info`, `_pthread_rwlock_t`, `pthread_atomic`, `pthread_condattr`, `pthread_handle_struct`, `pthread_key_struct`, `pthread_request`, `pthread_start_args`, `sched_param`, `timespec`.
- Important macros include: `COND_CLOCK_BITS`, `COND_NWAITERS_SHIFT`, `CURRENT_STACK_FRAME`, `INITIAL_STACK_SIZE`, `MAX_SPIN_COUNT`, `MEMORY_BARRIER`, `NOMMU_INITIAL_THREAD_BOUNDS`, `PTHREAD_KEY_1STLEVEL_SIZE`, `PTHREAD_KEY_2NDLEVEL_SIZE`, `PTHREAD_START_ARGS_INITIALIZER`, `READ_MEMORY_BARRIER`, `SPIN_SLEEP_DURATION`, `STACK_SIZE`, `THREAD_GETMEM`, `THREAD_GETMEM_NC`, `THREAD_MANAGER_STACK_SIZE`, `THREAD_SETMEM`, `THREAD_SETMEM_NC`, `THREAD_STACK_START_ADDRESS`, `VERSION`, `WRITE_MEMORY_BARRIER`, `_INTERNALS_H`, `__PAGE_SIZE`.

## Control Flow
- There is no standalone runtime body; control flow is represented by the data relationships among descriptors, queues, manager requests, locks, cleanup stacks, and event buffers.
- Macros such as `THREAD_GETMEM` and `THREAD_SETMEM` abstract descriptor field access for architectures that need special TLS access forms.
- Manager request enums and descriptor fields drive thread creation, joining, cancellation, signal handling, and debugger event reporting in the implementation files.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Changing structure layout is ABI-sensitive for `libpthread`, `linuxthreads_db`, assembly helpers, and debugger integration.
- Descriptor fields participate in lock-free or signal-interrupted paths, so type or ordering changes can introduce races.
- The header mixes public-facing pthread concepts with private runtime machinery; accidental exposure or mismatch with generated headers is risky.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
