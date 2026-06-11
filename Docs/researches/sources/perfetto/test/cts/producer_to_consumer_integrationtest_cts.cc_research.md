# Research: sources/perfetto/test/cts/producer_to_consumer_integrationtest_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer_to_consumer_integrationtest_cts.cc`
Purpose: CTS end-to-end validation that a consumer can trace events from app-hosted fake producers in activity/service/isolated-service processes. Important symbols: `PerfettoCtsTest::TestMockProducer`, deterministic random seed/event count, and three tests differing only by producer datasource name. Dependencies: Android app startup/process-wait helpers, `TestHelper`, `FakeProducer` test config fields. Integration role: verifies registration, delivery, and deterministic payload ordering across Android component boundaries. Risks/study notes: skips watch devices entirely; asserts packet count equals event count, so extra service packets would break expectations.
