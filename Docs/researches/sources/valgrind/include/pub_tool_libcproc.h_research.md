# Research: sources/valgrind/include/pub_tool_libcproc.h

## Purpose

`pub_tool_libcproc.h` declares tool-facing process, environment, timing, resource-limit, and fork/exec wrappers. It gives tools controlled access to process state without using host libc directly.

## Important APIs and Data Structures

Globals include `VG_(client_envp)`, `VG_(libdir)`, and `VG_(LD_PRELOAD_var_name)`. Environment and command helpers include `VG_(getenv)`, `VG_(client_fname)`, and `VG_(client_cmd_and_args)`. Process APIs include `VG_(waitpid)`, `VG_(system)`, `VG_(spawn)`, `VG_(fork)`, `VG_(execv)`, and `VG_(sysctl)`. Resource APIs include `VG_(getrlimit)`, `VG_(setrlimit)`, and `VG_(prctl)`. Identity/timing APIs include `VG_(gettid)`, `VG_(getpid)`, `VG_(getppid)`, `VG_(getpgrp)`, `VG_(geteuid)`, `VG_(getegid)`, `VG_(read_millisecond_timer)`, `VG_(gettimeofday)`, platform-gated `VG_(clock_gettime)`, and `VG_(get_user_milliseconds)`. `VG_(atfork)` registers pre, parent, and child callbacks typed as `vg_atfork_t`.

## Control Flow

Callers read process metadata, execute controlled process operations, or register atfork callbacks. `client_fname` and `client_cmd_and_args` copy into caller buffers with explicit size handling. Timing calls read wall-clock or CPU-use counters.

## Dependencies

It includes `pub_tool_basics.h` and `pub_tool_vki.h` for kernel structures such as `vki_rlimit`, `vki_timeval`, `vki_timezone`, `vki_timespec`, and `vki_clockid_t`. Some declarations are OS-gated.

## Integration Points

The header supports logging, vgdb messages, child Valgrind launches, environment-sensitive filename expansion, process-control tools, atfork bookkeeping, and resource-limit manipulation during startup or tool execution.

## Risks

Buffer size contracts for `client_fname` and `client_cmd_and_args` must be followed. `clock_gettime` is not declared for Darwin in this header. Fork/exec wrappers can interact with Valgrind scheduler and locks, so atfork callbacks must be careful. `client_envp` is core-owned process state.

## Test and Build Signals

Signals include process identity smoke tests, environment lookup, fork/exec and atfork tests, resource-limit wrappers, timer monotonicity expectations, Darwin build coverage for missing `clock_gettime`, and FreeBSD `getosreldate` builds.
