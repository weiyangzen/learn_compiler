# Research: sources/newlib-cygwin/winsup/cygwin/profil.c

## Purpose

`profil.c` implements a Win32-backed equivalent of Unix `profil(2)` for Cygwin. It periodically samples program counters from the main thread and other pthreads and increments bins in a user-provided profiling buffer.

## Important APIs/Data Structures

The exported APIs are `profile_ctl(struct profinfo *p, char *samples, size_t size, size_t offset, uint32_t scale)` and `profil(char *samples, size_t size, size_t offset, uint32_t scale)`.

Important data structures are the global `static struct profinfo prof`, `profinfo` fields such as `counter`, `lowpc`, `highpc`, `scale`, `targthr`, `profthr`, and `quitevt`, and macros from `profil.h` such as `PROFIDX`, `PROFADDR`, and `PROF_HZ`.

## Control Flow

`profil` delegates to `profile_ctl` using the global `prof`. `profile_ctl` validates the scale, turns off any existing profiler, clears and initializes the sample buffer when scale is nonzero, registers an atfork child callback, and starts profiling.

`profile_on` duplicates the current thread handle, creates a quit event, creates a sampling thread, and raises that thread's priority. The sampling thread loops until the quit event is signaled, samples the target thread with `get_thrpc`, asks Cygwin internals to sample all pthreads, and sleeps for `SLEEPTIME`.

`get_thrpc` suspends a thread, reads its control context, extracts the instruction pointer, and resumes the thread. `profthr_byhandle` maps the sampled PC into the profiling counter if it lies within `[lowpc, highpc)`. `profile_off` signals the sampler and closes thread/event handles. `profile_child` repairs stale handles and clears counters after fork.

## Dependencies

The file depends on Windows thread/context APIs (`SuspendThread`, `GetThreadContext`, `ResumeThread`, `CreateThread`, events, and handles), `pthread_atfork`, Cygwin's `cygwin_internal(CW_CYGHEAP_PROFTHR_ALL, ...)`, and architecture-specific context access through `register.h`.

## Integration Points

This implementation integrates with gprof-style consumers through `profil`, with Cygwin pthread enumeration through `cygwin_internal`, and with fork handling through `pthread_atfork`. It samples all known pthreads but uses one global profiling configuration.

## Risks

Suspending threads for sampling can race with thread exit and may fail for invalid or inaccessible handles. The profiler assumes a single global `profinfo`, so concurrent profiling sessions are not independent. Counter increments are unsynchronized and can lose updates if sampled from multiple paths. Fork handling must replace Windows handles because inherited numeric handle values are not valid in the child.

## Test/Build Signals

Tests should cover turning profiling on and off, zero scale disabling, invalid scale `EINVAL`, nonempty sample buffer increments under CPU activity, fork child reinitialization, and programs with multiple pthreads. Build signals include correct architecture-specific `_CX_instPtr` mapping and availability of Cygwin profiling internals.
