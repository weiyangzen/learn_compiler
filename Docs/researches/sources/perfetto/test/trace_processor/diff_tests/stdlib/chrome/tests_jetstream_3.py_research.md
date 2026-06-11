# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_jetstream_3.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/tests_jetstream_3.py`
Purpose: regression suite for the JetStream 3 benchmark module.

- `ChromeJetStream3Stdlib(TestSuite)` tests `chrome.jetstream_3`.
- `test_jetstream_3_measure` validates normalized benchmark rows: `name`, `top_level_name`, `iteration`, `subtest`, `dur`.
- `test_jetstream_3_score` validates per-top-level benchmark scores, and `test_jetstream_3_total_score` checks aggregate `chrome_jetstream_3_score()`.
- Dependencies: one real gzipped trace and standard diff-test harness types; several imported symbols (`Path`, `Metric`, `Json`, `TextProto`) are unused here.
- Integration role: locks down score computation and event-to-benchmark extraction for a newly added benchmark family.
- Risks: file header says 2026, which stands out from neighboring files and may reflect future-dated metadata rather than logic; unused imports suggest light hygiene drift.
- Study note: benchmark score formatting precision is part of the contract.
