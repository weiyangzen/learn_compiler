# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/desktop_mode_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/desktop_mode_tests.py`
- Purpose: stdlib tests for desktop-mode window lifetime reconstruction from statsd-style traces.
- Important symbols: `DesktopMode(TestSuite)`, module `android.desktop_mode`, table `android_desktop_mode_windows`.
- Dependencies/integration: uses multiple fixture traces covering add/update/remove, missing add/remove, session resets, multiple windows, and instance-id reuse.
- Risks/study notes: the contract clearly tolerates partial event streams by synthesizing `ts/dur` even when raw add/remove timestamps are null.
