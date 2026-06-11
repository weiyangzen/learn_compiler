# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/tests.py`
- Purpose: major Chrome metric diff-test suite covering histogram/user-event/study hashes, reliable range, slice names, stack samples, proto content, and more.
- Important symbols: `ChromeMetrics(TestSuite)` methods returning `DiffTestBlueprint`s with inline textproto/csv expectations or referenced SQL files. Several tests reuse helper SQL like `chrome_reliable_range_test.sql` and `proto_content_test.sql`.
- Dependencies/integration: imported by `include_index.py`; binds real data traces, synthetic textproto traces, and metric SQL names.
- Risks/study notes: this file defines the visible contract for many Chrome metrics. Inline golden outputs are concise but semantically dense, especially around reliable-range reasons and proto-content tables.
