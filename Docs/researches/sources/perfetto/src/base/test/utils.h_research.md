# Research: sources/perfetto/src/base/test/utils.h

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/utils.h`
Declares `GetTestDataPath` and defines `EXPECT_DCHECK_DEATH` / `ASSERT_DCHECK_DEATH` macros that adapt to whether DCHECKs and death tests are enabled. Integration role is test portability scaffolding. Study point: in non-DCHECK builds these macros intentionally execute the statement without expecting death, preserving side effects.
