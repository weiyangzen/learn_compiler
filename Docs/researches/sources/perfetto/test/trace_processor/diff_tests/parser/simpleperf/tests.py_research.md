# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/tests.py`
- Purpose: end-to-end simpleperf parser suite covering report output parity, counter tracks, build IDs, clock alignment, cmdline, synthetic events, missing CPUs, unwinding, JIT/APK symbolization, SPE data, summary trees, and global counters.
- Important symbols: `Simpleperf(TestSuite)`, extensive reuse of the SQL helpers, `INCLUDE PERFETTO MODULE linux.perf.spe` and `linux.perf.samples`.
- Dependencies/integration: validates core simpleperf ingestion into `perf_session`, `perf_counter_track`, `perf_sample`, `stack_profile_*`, `thread`, `process`, and derived stdlib views.
- Risks/study notes: comments note one intentional mismatch with simpleperf around thread renames; this file is the main spec for supported perf.data features in this subset.
