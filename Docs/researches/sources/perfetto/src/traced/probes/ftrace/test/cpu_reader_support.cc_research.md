# Research: sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/test/cpu_reader_support.cc`
Purpose: test utility layer for building cached `ProtoTranslationTable`s from fixture directories and converting `xxd` dumps into binary pages. `GetTable` memoizes both `Tracefs` and tables in `base::NoDestructor` maps.

Important symbols/configuration: `GetTable` falls back to `base::GetTestDataPath` for OSS fuzz cwd issues; `PageFromXxd` parses colon-prefixed hex lines into a page-sized buffer initialized with `0xfa`. Risks/study notes: the cache intentionally breaks strict test isolation; `PageFromXxd` assumes a specific `xxd` layout and uses `PERFETTO_CHECK` heavily.
