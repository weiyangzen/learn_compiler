# Research: sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser_unittest.cc

Source group: `group-007548-4cf3b734029e`
Grouped report: `Docs/researches/groups/group-007548-4cf3b734029e_research.md`

## `sources/perfetto/src/traced/probes/ftrace/cpu_stats_parser_unittest.cc`
Purpose: unit coverage for `DumpCpuStats` against representative tracefs stats text.

Important symbols/configuration:
- Single test `CpuStatsParserTest.DumpCpu`.
- Fixture text covers all supported keys, including irregular whitespace around `dropped events`.

Dependencies:
- `cpu_stats_parser.h` and `ftrace_stats.h`.
- gtest assertions, including `EXPECT_DOUBLE_EQ` for timestamp fields.

Integration role:
- Locks down the accepted textual format and confirms that integer/double extraction works for typical tracefs output.

Risks:
- Coverage is narrow: no malformed input cases, no `DumpAllCpuStats`, and no missing-key behavior verification.
- Because only one golden example is tested, future changes to accepted labels/order are not strongly constrained.

Study notes:
- The whitespace-tolerant `dropped events` line is the most informative assertion here; it confirms parsing depends only on locating `:` and not on exact spacing.
