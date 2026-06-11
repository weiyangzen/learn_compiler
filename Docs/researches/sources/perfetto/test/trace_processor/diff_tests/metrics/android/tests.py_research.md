# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/tests.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/tests.py`
- Purpose: Android trace-processor diff-test suite registering many metric validations.
- Important symbols: `AndroidMetrics(TestSuite)` with `DiffTestBlueprint` methods that bind traces, SQL metrics, and expected outputs. It mixes synthetic `Path(...)`, repository data traces via `DataPath(...)`, inline `TextProto`, and `MetricV2SpecTextproto`.
- Dependencies/integration: acts as the suite-level manifest consumed by `include_index.py`; covers metrics like ANR, binder, blocking calls, boot, broadcasts, Wattson, multiuser, ad services, etc.
- Risks/study notes: this file is the authoritative mapping from fixture to metric under test. It is broad, and many expectations are inline textproto/csv, so edits here directly redefine golden behavior.
