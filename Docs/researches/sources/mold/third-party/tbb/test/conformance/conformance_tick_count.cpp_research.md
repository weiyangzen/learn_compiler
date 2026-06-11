# Research: sources/mold/third-party/tbb/test/conformance/conformance_tick_count.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_tick_count.cpp`
Purpose: checks `tick_count` construction, subtraction ordering, interval arithmetic, and resolution truncation properties. Key helpers are `WaitForDuration` and `CheckNear`, with interval operations validated through `interval_t`.
Dependencies/integration: uses `oneapi/tbb/tick_count.h`, a template-helper include, and standard type traits; it is independent of scheduler APIs. Risks/study notes: time-based tests can be inherently flaky under coarse timers or virtualization, but the file mitigates that by busy-waiting until non-zero deltas and using tolerance-based comparisons.
