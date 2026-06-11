# Research: sources/perfetto/src/base/utils_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/utils_unittest.cc`
- Purpose: unit coverage for generic utility helpers such as `ArraySize`, pipe/file IO wrappers, EINTR retry macro behavior, alignment, hex dump formatting, file copying, file sizing, and Windows `OpenFstream` binary-mode semantics.
- Important symbols/config: `PipeBlockingRW` stress-tests blocking pipe reads/writes with randomized chunking; `EintrWrapper` validates `PERFETTO_EINTR`; `CopyFileContents` cases check offset preservation and special-file handling.
- Dependencies/integration: uses temp files/dirs, platform file APIs, signals/fork on POSIX, and `test/status_matchers.h` for `Status` assertions.
- Risks/study notes: tests document subtle contracts more than algorithmic complexity, especially “preserve source fd offset”, “read zero-length special files”, and Windows always-binary `FILE*` behavior.
