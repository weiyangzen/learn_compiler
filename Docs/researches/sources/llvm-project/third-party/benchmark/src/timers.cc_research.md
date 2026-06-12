# Research: sources/llvm-project/third-party/benchmark/src/timers.cc

## Purpose
This source implements wall-clock timestamp formatting and CPU-time queries for process and thread timing.

## Important APIs/Data Structures
It defines `ProcessCPUUsage`, `ThreadCPUUsage`, and `LocalDateTimeString`. Internal overloads of `MakeTime` convert platform structures such as `FILETIME`, `rusage`, `thread_basic_info_data_t`, and `timespec` to seconds.

## Control Flow
`ProcessCPUUsage()` chooses Windows `GetProcessTimes`, QuRT ticks, Emscripten time, `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)`, or `getrusage(RUSAGE_SELF)`. `ThreadCPUUsage()` chooses Windows thread times, QuRT, macOS Mach thread info, Emscripten/process fallback, RTEMS/zOS process fallback, Solaris LWP usage, or `CLOCK_THREAD_CPUTIME_ID`. `LocalDateTimeString()` formats RFC3339 local time with timezone fallback to `-00:00`.

## Dependencies
The file depends on platform headers, C time/resource APIs, internal macros, checks/logging, and `string_util.h`.

## Integration Points
`thread_timer.h` calls process and thread CPU functions. `reporter.cc` uses `LocalDateTimeString()` in benchmark context output. `sysinfo.cc` uses `ChronoClockNow()` from the paired header for frequency estimation.

## Risks
Failures in CPU-time system calls terminate via `DiagnoseAndExit`. Some platforms only approximate thread CPU as process or wall time. Windows localtime/gmtime use carries a noted race risk.

## Test/Build Signals
`internal_threading_test.cc` validates real/manual/process/thread timing combinations. Reporter context output indirectly checks `LocalDateTimeString()` except on platforms where it is disabled.
