# Research: sources/uclibc-ng/libpthread/linuxthreads_db/thread_db.h

## Purpose
Defines the public `libthread_db` API used by debuggers to inspect LinuxThreads pthread processes.

## Important APIs/Data Structures
Important definitions include error/status enums, thread state/type enums, `td_thragent_t`, `td_thrhandle_t`, `td_thr_events_t`, event message and notify structures, `td_thrinfo_t`, iterator callbacks, and all `td_ta_*`/`td_thr_*` prototypes.

## Control Flow
No runtime body is present. The header establishes ABI, event bit manipulation macros, public structures, and function signatures consumed by debugger clients and implemented by sibling `td_*.c` files.

## Dependencies
Depends on `pthread.h`, integer types, process/procfs register types, and opaque debugger process handles.

## Integration Points
Installed as `include/thread_db.h` when LinuxThreads debug support is enabled; it is the contract between debuggers and `libthread_db`.

## Risks
Enum values, structure layout, and event bit size are ABI-sensitive. Extending events beyond the two-word event mask requires coordinated macro and implementation changes.

## Test/Build Signals
Validate by compiling debugger clients against the installed header and running thread enumeration, event, register, TLS, and TSD debugger tests.
