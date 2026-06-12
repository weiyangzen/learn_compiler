# Research: sources/newlib-cygwin/newlib/libc/sys/rtems/include/sys/_pthreadtypes.h

## Purpose
Defines pthread ABI types, synchronization object layouts, and static initializer values for RTEMS pthread support. It is declaration-only in this source set, so behavior is compile-time ABI/API exposure rather than runtime execution. The file is 257 lines / 7697 bytes.

## Important APIs/Data Structures
Visible macro surface:
- `_SYS__PTHREADTYPES_H_`
- `PTHREAD_SCOPE_PROCESS` = `0`
- `PTHREAD_SCOPE_SYSTEM` = `1`
- `PTHREAD_INHERIT_SCHED` = `1      /* scheduling policy and associated */`
- `PTHREAD_EXPLICIT_SCHED` = `2      /* set from provided attribute object */`
- `PTHREAD_CREATE_DETACHED` = `0`
- `PTHREAD_CREATE_JOINABLE` = `1`
- `PTHREAD_PROCESS_PRIVATE` = `0 /* visible within only the creating process */`
- `PTHREAD_PROCESS_SHARED` = `1 /* visible too all processes with access to */`
- `PTHREAD_PRIO_NONE` = `0`
- `PTHREAD_PRIO_INHERIT` = `1`
- `PTHREAD_PRIO_PROTECT` = `2`
- `PTHREAD_MUTEX_NORMAL` = `0`
- `PTHREAD_MUTEX_RECURSIVE` = `1`
- ... plus 6 additional macro definitions.

Visible typedefs:
- `__uint32_t pthread_t`
- `__uint32_t pthread_key_t`

Visible structures:
- `sched_param`
- `_Chain_Node`
- `_RBTree_Node`
- `_Priority_Node`
- `_Mutex_recursive_Control`
- `_Scheduler_Control`
- `_Thread_queue_Queue`
- `_Ticket_lock_Control`

## Control Flow
There is no runtime control flow. The effective flow is preprocessor-driven: include guards prevent duplicate definitions, visibility and feature macros select declarations, and consumers receive constants, typedefs, structures, and prototypes at compile time.

## Dependencies
Visible includes are `<sys/sched.h>`, `<sys/cpuset.h>`, `<sys/lock.h>`. These are compile-time dependencies; only files in this work item were inspected for this report.

## Integration Points
Threading, synchronization, and affinity code uses this header for shared type layout, initializers, and macro contracts. Referenced external headers or implementations are integration boundaries unless they are also in the listed file set.

## Risks
- Macro values are ABI-visible; changing flags, command numbers, sizes, or limits can break source compatibility or binary expectations.
- Structure layout and padding are part of the library/application or user/kernel contract.

## Test/Build Signals
Compile-only smoke tests should include this header in C and C++ translation units, preferably beside adjacent listed headers that share the same types. ABI-sensitive headers should also have selected `sizeof`, field-availability, and representative macro-value assertions. No standalone executable test is present in this file.
