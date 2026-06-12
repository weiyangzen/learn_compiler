# Research: sources/valgrind/coregrind/pub_core_threadstate.h

## Purpose
This header defines Valgrind core thread state: the `ThreadState` record, the global `VG_(threads)` table, scheduler-visible thread status enums, and basic lookup/counting helpers. It is the public core contract for modules that need to inspect or update thread metadata while leaving complex scheduling behavior to the scheduler implementation.

## Important APIs/Data Structures
- `ThreadStatus` models slot lifecycle and scheduler states: `VgTs_Empty`, `VgTs_Init`, `VgTs_Runnable`, `VgTs_WaitSys`, `VgTs_Yielding`, and `VgTs_Zombie`.
- `VgSchedReturnCode` records why a thread is exiting or continuing: no exit, thread exit, process exit, or fatal signal.
- `ThreadArchState` holds the LibVEX-mandated guest architectural state, two shadow states, and spill bytes with strict `LibVEX_GUEST_STATE_ALIGN` alignment.
- `ThreadOSstate` stores kernel identity, stack registration, exit details, and platform-specific state for Darwin Mach traps/workqueues or Solaris LWP/context simulation.
- `ThreadState` combines identity, status, exit reason, architecture state, signal masks/queues, client stack metadata, alternate signal stack, OS state, error-disable counter, scheduler jump buffer, name, and ptrace marker.
- Globals: `VG_(threads)`, `VG_(inner_threads)`, and `VG_(running_tid)`.
- Core helpers include `VG_(init_Threads)`, `VG_(get_ThreadState)`, `VG_(is_valid_tid)`, `VG_(is_running_thread)`, `VG_(is_exiting)`, `VG_(count_living_threads)`, `VG_(count_runnable_threads)`, `VG_(lwpid_to_vgtid)`, and `VG_(lwpid_to_vgtid_dead_ok)`.

## Control Flow
Thread slots move through the documented state machine: empty slots are initialized, become runnable, can wait in syscalls or yield, and eventually become zombies before returning to empty. Runtime code reads the global thread table by `ThreadId`, updates scheduling fields as ownership permits, and uses the helper functions to validate tids, count runnable/living threads, and map kernel LWP ids back to Valgrind thread ids.

## Dependencies
The header depends on tool-facing thread identifiers from `pub_tool_threadstate.h`, minimal jump buffers from `pub_core_libcsetjmp.h`, kernel signal/stack types through `pub_core_vki.h`, guest register state from `pub_core_guest.h`, and LibVEX alignment/spill constants from `libvex.h`.

## Integration Points
Scheduler, signal, syscall, stack, gdbserver, and platform wrappers all depend on this contract. The `vgdb-invoker-ptrace.c` implementation reads `ThreadStatus` and LWP offsets from a target Valgrind process via the shared vgdb metadata, so layout changes must remain coordinated with gdbserver-shared offset publication.

## Risks
Adding fields to `ThreadOSstate` requires matching initialization in `os_state_clear()`. Misalignment of `ThreadArchState` breaks VEX code generation assumptions. Incorrect status transitions can leave slots uncollectable or runnable threads invisible. Platform-specific fields are guarded by OS/arch macros, so portability bugs can hide until building those targets.

## Test/Build Signals
Compile signals come from all coregrind modules that include this header and from platform builds with different `VGO_*` and `VGP_*` defines. Runtime signals include thread creation/exit tests, signal delivery tests, scheduler behavior, vgdb attach behavior, and any assertion checking guest-state alignment during pre-run checks.
