# Research: sources/perfetto/tools/touch_file.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/touch_file.py`
- Purpose: creates or updates an empty file, mainly so GN can model no-op metadata-propagation actions with a real output.
- Important symbols: `touch(fname, times=None)` opens in append mode then calls `os.utime`.
- Dependencies/integration: tiny helper for build graph plumbing.
- Risks/study notes: no validation that `--output` is provided; no parent-directory creation.
