# Research: sources/systemtap/scripts/probe_perf/bench.c

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/scripts/probe_perf/bench.c`
- Purpose: benchmark workload binary instrumented with SDT markers and manual cycle measurements to estimate per-probe overhead across representative algorithms.
- Important symbols: `rdtsc()` serializes with `cpuid` and returns x86_64 cycle counts; `BENCH_*` probe macros from `bench_.h` are emitted around hot operations in `Permute`, `tower`, `Try`, `Innerproduct`, `Trial`, `Quicksort`, `Insert`, `Bubble`, and `Fft`; `*_cycles_idx/avg` globals accumulate up to `CYCLES_HBOUND` samples.
- Dependencies/config: depends on generated `bench_.h`/`bench_.o` from DTrace/SystemTap SDT tooling; `NO_STAP_SDT` disables SDT macros; `LOOP` sets workload repetition count; build assumes x86_64 for meaningful `rdtsc`.
- Integration role: workload source consumed by `bench.sh`; produces both exercised probe sites and self-reported average cycle counts that the shell script combines with SystemTap outputs and wall-clock timing.
- Risks/study notes: old K&R-style C declarations and pervasive globals make maintenance harder; `calloc(CYCLES_HBOUND,sizeof(long))` is assigned to `long (*)[CYCLES_HBOUND]`, which works by layout but is awkward; averages divide by `*_cycles_idx` without zero checks; `rdtsc()` returns `0` on non-x86_64, making results meaningless there.
