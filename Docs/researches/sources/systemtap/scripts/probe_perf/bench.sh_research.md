# Research: sources/systemtap/scripts/probe_perf/bench.sh

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/scripts/probe_perf/bench.sh`
- Purpose: shell driver that builds the benchmark in several SDT modes, compiles a SystemTap script for it, runs baseline and instrumented executions, and summarizes probe overhead.
- Important symbols/config: `stap_test()` performs `dtrace -G`, header generation, `gcc` compile with `-D<mode> -DLOOP=10`, `stap -p4` module generation, `staprun`, and final `awk` aggregation; supported labels are `NO_STAP_SDT`, `STAP_SDT_V1`, `STAP_SDT_V2`, `STAP_SDT_V3`.
- Dependencies: requires working `dtrace`, `gcc`, SystemTap install tree, `bench_.d`, `bench.stp`, compatible `sys/sdt.h`, `/usr/bin/time`, and `taskset`.
- Integration role: top-level performance experiment harness for comparing static user probes and dynamic instrumentation variants using the same workload binary.
- Risks/study notes: assumes CPU affinity `taskset 1` syntax and specific tool availability; parses human-readable `/usr/bin/time` output, so locale/format drift can break AWK rules; limited error handling and no quoting around some variables make it brittle in unusual paths.
