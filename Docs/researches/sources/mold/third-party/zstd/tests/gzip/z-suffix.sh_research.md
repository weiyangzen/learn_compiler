# Research: sources/mold/third-party/zstd/tests/gzip/z-suffix.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/z-suffix.sh`
- Purpose: validates custom suffix handling with `-Sz`.
- Important symbols/configuration: compresses `F` to `Fz`, then decompresses back and compares with backup `G`.
- Dependencies/integration: uses `init.sh`, `gzip`, `compare`.
- Risks/study notes: there are two visible script defects: `fail` is never initialized, and `compare F G || fail\1` looks like a typo that would invoke `fail1` rather than set `fail=1`. This file is worth checking against upstream.
