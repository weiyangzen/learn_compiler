# Research: sources/llvm-project/third-party/benchmark/src/sysinfo.cc

## Purpose
This source gathers host system metadata for benchmark context: CPU count, scaling state, cycle frequency, cache hierarchy, load average, and system name.

## Important APIs/Data Structures
It implements `CPUInfo::Get`, `CPUInfo::CPUInfo`, `SystemInfo::Get`, and `SystemInfo::SystemInfo`. Internal helpers include `CpuScaling`, `GetCacheSizes*`, `GetSystemName`, `GetNumCPUs`, `ThreadAffinityGuard`, `GetCPUCyclesPerSecond`, and `GetLoadAvg`.

## Control Flow
On construction, `CPUInfo` computes logical CPU count, checks CPU scaling, estimates or queries cycles per second, collects cache info, and reads load averages. Platform branches use Linux sysfs and `/proc/cpuinfo`, BSD/macOS `sysctl`, Windows APIs and registry, Solaris kstat, QNX syspage, QuRT APIs, and fallback cycle-clock estimation while trying to pin the thread.

## Dependencies
The file depends on platform system headers, `benchmark/benchmark.h`, `cycleclock.h`, `check.h`, `log.h`, `string_util.h`, and `timers.h`. It also uses filesystem reads, `getloadavg`, random-number work for frequency estimation, and thread-affinity APIs when available.

## Integration Points
`BenchmarkReporter::Context` uses `CPUInfo::Get()` and `SystemInfo::Get()` to print benchmark context. CPU count also affects `ThreadPerCpu` registrations and multi-threaded test sizing.

## Risks
This is highly platform-sensitive. Missing sysfs entries, restricted affinity APIs, malformed cache files, virtualized zero CPU frequencies, and unsupported OS branches can alter metadata or terminate through `PrintErrorAndDie`. Frequency values are metadata only but can influence human interpretation of results.

## Test/Build Signals
Reporter output tests indirectly exercise this through printed context. Multi-threaded registration tests and `ThreadPerCpu` benchmarks reveal CPU-count issues, but many platform branches depend on build matrix coverage rather than local unit assertions.
