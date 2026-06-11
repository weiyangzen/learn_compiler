# Research: sources/mold/third-party/zstd/tests/gzip/znew-k.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/znew-k.sh`
- Purpose: checks `znew -K` works without needing external `compress(1)`.
- Important symbols/configuration: shadows `compress` with a failing local script; creates a `.Z` file via gzip output; `znew -K` must succeed and preserve the original file.
- Dependencies/integration: uses `init.sh`, `gzip`, `znew`, PATH precedence via `path_prepend_ .`.
- Risks/study notes: validates wrapper-tool dependency isolation. The basename-length comment hints at filename-sensitive internal logic.
