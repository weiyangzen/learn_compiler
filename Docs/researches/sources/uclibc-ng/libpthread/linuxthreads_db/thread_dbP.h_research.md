# Research: sources/uclibc-ng/libpthread/linuxthreads_db/thread_dbP.h

## Purpose
Provides private implementation support for LinuxThreads `libthread_db`.

## Important APIs/Data Structures
Important structures and helpers include the symbol index enum, `LOG`, `struct td_thragent`, `struct agent_list`, `__td_agent_list`, inline `ta_ok`, and `td_lookup`.

## Control Flow
Every `td_*.c` implementation includes this header, logs through `LOG`, validates agents with `ta_ok`, and uses cached target addresses or `td_lookup` for process-service access.

## Dependencies
Depends on `proc_service.h`, `thread_db.h`, LinuxThreads `internals.h`, and libc hidden-symbol annotations.

## Integration Points
Shared private layer tying exported thread-db APIs to LinuxThreads target symbols and debugger callbacks.

## Risks
The global agent list is simple and unsynchronized. Cached target addresses must match the inferior libpthread instance and become stale after exec or incompatible library changes.

## Test/Build Signals
Build all `td_*.c` files; test multiple agent creation/deletion and stale-agent rejection.
