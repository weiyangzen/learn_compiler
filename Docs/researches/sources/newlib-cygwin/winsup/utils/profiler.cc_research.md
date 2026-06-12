# Research: sources/newlib-cygwin/winsup/utils/profiler.cc

## Purpose

`profiler.cc` implements Cygwin's sampling profiler. It launches or attaches to a process under the Windows debug API, periodically samples each profiled thread's instruction pointer, records hits in `.text` section buckets for the main executable and loaded DLLs, and emits `gmon.out`-style files for use by profiling tools.

## Important APIs and Data Structures

- `span_list` describes an executable image range: module name, base address, `.text` bounds, hit counters, and buckets.
- `thread_list` tracks debugged thread IDs, handles, and optional names.
- `child_list` tracks each profiled process, profiler control event/thread, debug process handle, context buffer, threads, and spans.
- Core helpers include `sample()`, `bump_bucket()`, `profiler()`, `start_profiler()`, `dump_profile_data()`, `find_text_section()`, `add_span()`, `attach_process()`, `create_child()`, and `profile1()`.
- Windows APIs include `DebugActiveProcess`, `WaitForDebugEvent`, `ContinueDebugEvent`, `CreateProcess`, `SuspendThread`, `GetThreadContext`, `NtQueryObject`, and `ReadProcessMemory`.

## Control Flow

`main()` parses profiler options, validates `-p` versus command input, honors `GMON_OUT_PREFIX`, allocates a Cygwin drive map, and calls `doprofile()`. `doprofile()` either attaches to an existing PID or creates a debugged child. `profile1()` processes debug events, adding children, threads, and DLL spans as they appear. Each child gets a sampler thread that loops over tracked threads, samples instruction pointers at `samplerate`, and increments span buckets. On process exit, `remove_child()` stops the sampler and writes one profile file per image with samples.

## Dependencies

This file depends on Cygwin internals (`cygwin_internal`, `path.h`, `register.h`, `gmon.h`, GCC SEH status constants), PE image headers, Win32 debugging, NT object queries, and C runtime file I/O.

## Integration Points

It integrates with Cygwin PID translation, path conversion, debugger event streams, and the `gmon` file format. Build settings must match architecture-specific register access via `context->_CX_instPtr` and PE machine checks.

## Risks

The profiler is invasive: it debugs and suspends target threads, so permissions, anti-debug behavior, or timing-sensitive programs can affect results. Only `.text` sections are profiled, with a TODO for other executable regions. Several diagnostic buffers use `sprintf`/`vsprintf`. Some code comments and lines are duplicated, suggesting old maintenance drift.

## Test and Build Signals

Build signals include successful compilation for supported Windows architectures and availability of Cygwin private headers. Runtime signals include valid gmon files per sampled image, correct handling of child/fork profiling, clean detach on exit, and useful errors for wrong-architecture targets or missing `.text` sections.
