# Research: sources/llvm-project/third-party/benchmark/src/perf_counters.cc

## Purpose
Implements optional Linux performance-counter support via libpfm/perf events, with a no-op fallback when libpfm is unavailable.

## Important APIs/Data Structures
Implements `PerfCounterValues::Read`, `PerfCounters::kSupported`, `PerfCounters::Initialize`, `IsCounterSupported`, `Create`, `CloseCounters`, move assignment, and `PerfCountersMeasurement` construction. It manages counter names, file descriptors, and group leader descriptors.

## Control Flow
With `HAVE_LIBPFM`, `Create` initializes libpfm, encodes requested counter names, opens perf event file descriptors with grouping and retries, enables group leaders, and returns a counter set. Reads gather group values and compact away read-format padding. Without libpfm, support functions return false/no counters and log when counters were requested.

## Dependencies
Depends on `perf_counters.h`, logging, C string/memory utilities, optional libpfm headers, Linux perf event APIs, `ioctl`, `read`, and `close` through included headers in the companion header/platform stack.

## Integration Points
`benchmark.cc` constructs `PerfCountersMeasurement` from `--benchmark_perf_counters`; `State` starts/stops measurement around timed sections; `BenchmarkRunner` warns about threaded usage and validates setup.

## Risks
Perf counters are platform- and permission-sensitive. Counter groups can fail due to hardware limits, unknown names, interrupted syscalls, or permission restrictions. The code silently drops unsupported counters after warnings, and threaded benchmarks report combined usage that may surprise users. File descriptor cleanup relies on `CloseCounters` and move assignment behavior.

## Test/Build Signals
Signals include builds with and without `HAVE_LIBPFM`, warning behavior for unsupported counters, successful counter collection on Linux with permissions, max-counter handling, and correct cleanup under move/destruction paths.
