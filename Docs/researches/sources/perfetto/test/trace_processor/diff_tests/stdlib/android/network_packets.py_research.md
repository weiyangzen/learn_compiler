# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/network_packets.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/network_packets.py`
Purpose: unit-style SQL tests for Android network packet uptime helper macros/functions.

- `AndroidNetworkPackets(TestSuite)` tests `android.network_packets` using inline `WITH TestData(...) AS (VALUES ...)` instead of trace data.
- `android_network_uptime_spans!(TestData, (iface), 10)` validates span coalescing by interface with a 10-unit gap threshold and aggregation of `packet_count` and `packet_length`.
- `android_network_uptime_cost!(...)` validates per-row attribution of “uptime cost” back onto source IDs.
- Dependencies are only the diff-test harness and the stdlib SQL module.
- Integration role: catches regressions in macro logic without needing parser input.
- Risks: semantics of the gap threshold and overlap handling are only implied by expected output, so future readers need the SQL module for full intent.
- Study note: this file is effectively executable specification for the packet-span aggregation API shape.
