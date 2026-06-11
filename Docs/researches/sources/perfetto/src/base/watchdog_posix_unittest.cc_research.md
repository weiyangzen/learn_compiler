# Research: sources/perfetto/src/base/watchdog_posix_unittest.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/base/watchdog_posix_unittest.cc`
- Purpose: focused parser test for `/proc/self/stat` decoding used by the watchdog.
- Important symbols/config: `ParseProcStat` writes a representative stat line into a temp file and verifies `utime`, `stime`, and `rss_pages`.
- Dependencies/integration: covers `ReadProcStat` via `watchdog_posix.h`, temp file utilities, and gtest.
- Risks/study notes: narrow but important because the production parser relies on fragile positional `sscanf` fields.
