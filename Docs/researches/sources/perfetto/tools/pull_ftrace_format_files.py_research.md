# Research: sources/perfetto/tools/pull_ftrace_format_files.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/pull_ftrace_format_files.py`
- Purpose: pulls tracing `format`, `available_events`, and header files from an attached Android device into `src/traced/probes/ftrace/test/data/...`.
- Important symbols/config: `ADB_PATH` is repo-local, not PATH-based; `ensure_single_device()` enforces one chosen device; `get_output_directory()` names snapshots from `ro.build.id`, `ro.build.product`, and kernel release.
- Dependencies/integration: uses `adb shell find ... | while read ... cat` to batch device-side reads efficiently, then reconstructs the file tree locally for test fixtures.
- Risks/study notes: assumes tracefs lives at `/sys/kernel/tracing`; parsing relies on `path: /sys/kernel/tracing/` sentinels not appearing in file bodies; output directory must not already contain files.
