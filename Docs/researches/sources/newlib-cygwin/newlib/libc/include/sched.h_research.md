# Research: sources/newlib-cygwin/newlib/libc/include/sched.h

## Purpose
This header declares POSIX scheduling APIs and CPU set helpers where the target feature profile supports them.

## Important APIs/data structures
It exposes `struct sched_param` through included system scheduler headers and declares functions such as `sched_yield`, `sched_get_priority_max`, `sched_get_priority_min`, `sched_rr_get_interval`, `sched_getscheduler`, `sched_setscheduler`, `sched_getparam`, and `sched_setparam`. GNU/RTEMS paths expose CPU affinity helpers and `cpu_set_t` operations.

## Control flow
Declarations are gated by POSIX scheduling, sporadic server, and GNU visibility macros, with RTEMS-specific CPU affinity extensions.

## Dependencies
It includes scheduler-related system headers, including `sys/sched.h` through the type layer, and uses `pid_t`, `time_t`/`timespec`, and `size_t` from system headers.

## Integration points
`pthread.h` includes `<sched.h>` for thread scheduling attributes. OS ports implement scheduler calls and CPU affinity behavior.

## Risks
Advertising scheduling functions without kernel support causes link or runtime stubs. CPU set layout must match the implementation and any pthread affinity APIs.

## Test/build signals
Compile tests should cover POSIX and GNU visibility combinations. Runtime tests should validate `sched_yield`, priority ranges, policy changes where permitted, and CPU set macros on supported targets.
