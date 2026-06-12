# Research: sources/newlib-cygwin/winsup/cygwin/sched.cc

## Purpose
This file implements Cygwin's POSIX scheduler and CPU affinity entry points on top of Windows process priority classes, thread priorities, processor groups, and affinity APIs. It exposes scheduler policy/priorities, `sched_yield`, CPU discovery, Linux-style affinity calls, and dynamic CPU set allocation.

## Important APIs/Data Structures
- POSIX APIs: `sched_get_priority_max`, `sched_get_priority_min`, `sched_getparam`, `sched_getscheduler`, `sched_rr_get_interval`, `sched_setparam`, `sched_setscheduler`, `sched_yield`, `sched_getcpu`, `sched_getaffinity`, `sched_setaffinity`.
- Cygwin/internal APIs: `sched_get_thread_priority`, `sched_set_thread_priority`, `sched_get_thread_affinity`, `sched_set_thread_affinity`, `__sched_getaffinity_sys`, `__cpuset_alloc`, `__cpuset_free`.
- Uses `pinfo` to find Cygwin process metadata (`sched_policy`, `sched_reset_on_fork`, `nice`, `dwProcessId`).
- Uses Windows priority classes, `GROUP_AFFINITY`, `PROCESSOR_NUMBER`, `KAFFINITY`, and Cygwin CPU set bit arrays.

## Control Flow
Priority queries validate policy and map normal policies to priority `0`, realtime policies to `1..32`. `sched_getparam` and `sched_setparam` resolve `pid == 0` to the current process, load `pinfo`, and query or update Windows process priority class. `sched_setscheduler` temporarily updates `pinfo::sched_policy`, applies parameters, and rolls back on failure before setting `SCHED_RESET_ON_FORK`.

Thread priority helpers map between POSIX priority `1..32` and Windows process-class-relative thread base priorities. Affinity helpers split `cpu_set_t` into Windows processor groups with `getgroup`, `setgroup`, and `whichgroup`. Getting affinity populates a CPU set from process or thread group affinity; setting process affinity rejects multi-group moves because Windows only allows process affinity changes within an existing group.

## Dependencies
The file depends on `winsup.h`, `miscfuncs.h`, `cygerrno.h`, `pinfo.h`, `clock.h`, `registry.h`, `<unistd.h>`, and `<sys/param.h>`. Windows dependencies include `OpenProcess`, `GetPriorityClass`, `SetThreadPriority`, `GetThreadGroupAffinity`, `SetThreadGroupAffinity`, `GetProcessGroupAffinity`, `SetProcessAffinityMask`, and registry access to `Win32PrioritySeparation`.

## Integration Points
The functions integrate with Cygwin's process table, nice-to-priority mapping helpers, pthread yield aliasing (`EXPORT_ALIAS(sched_yield, pthread_yield)`), and raw Linux syscall emulation for `taskset(1)` via `__sched_getaffinity_sys`. CPU group sizing comes from `__get_cpus_per_group` and `__get_group_count`.

## Risks
The scheduler semantics are approximations: Windows has no direct POSIX realtime scheduling model, so priority classes and thread priorities are mapped loosely. `sched_rr_get_interval` relies on registry policy and a fixed 10 ms clock tick comment. Affinity setting can fail for valid-looking CPU sets spanning multiple processor groups. Any change to `cpu_set_t` layout, processor group size, or process priority mapping can create subtle ABI and behavioral regressions.

## Test/Build Signals
Build signals include successful linkage against Windows scheduling and registry APIs. Runtime tests should cover invalid policies, `pid == 0`, missing `pinfo`, realtime and non-realtime priority ranges, thread priority round trips, CPU sets smaller than a group, multi-group rejection, raw syscall return size, and `pthread_yield` alias availability.
