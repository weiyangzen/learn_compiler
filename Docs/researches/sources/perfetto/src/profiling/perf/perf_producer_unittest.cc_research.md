# Research: sources/perfetto/src/profiling/perf/perf_producer_unittest.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/perf_producer_unittest.cc`
Focused tests for `PerfProducer::ShouldRejectDueToFilter`, covering PID allow/deny lists, cmdline glob filters, explicit exclusion precedence, process sharding, and `additional_cmdline_count` memoization. The helper injects synthetic cmdlines through the callback parameter, so tests are deterministic and isolated from `/proc`. This file is the strongest specification of target-filter semantics visible in the prompt. Risk gap: it does not cover producer behavior when cmdline reads fail, async proc-fd timeouts, or interactions between filter decisions and unwinder queueing.
