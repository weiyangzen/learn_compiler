# Research: sources/perfetto/src/profiling/memory/parse_smaps_unittest.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/parse_smaps_unittest.cc`
- Purpose: tests `ParseSmaps` against fixture files with and without trailing newline.
- Important symbols/config: `SmapsEntry` equality helper, `ParseSmapsTest.{Smoke,SmokeNoEol}`, fixtures under `src/profiling/memory/test/data/`.
- Dependencies/integration: depends on external `perfetto/profiling/parse_smaps.h`, test utilities, and gtest/gmock matchers.
- Risks/study notes: validates only pathname/size/private_dirty/swap extraction visible in `SmapsEntry`; parser implementation is not shown here, so this file mostly documents expected output shape and EOF handling.
