# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_stdlib_testsuites.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/chrome/chrome_stdlib_testsuites.py`
Purpose: registry of Chrome stdlib diff-test suites.

- Imports `ChromeStdlib`, `ChromeScrollJankStdlib`, `ChromeInteractions`, and `ChromeJetStream3Stdlib`.
- Exposes `CHROME_STDLIB_TESTSUITES` list in a stable order for reuse across Chromium and Perfetto repos.
- Integration role: decouples test discovery from suite definitions and keeps both repos aligned on the same suite set.
- Risks: ordering can matter if external runners depend on it; adding/removing suites here affects cross-repo parity.
- Study note: no logic beyond aggregation.
