# Research: sources/perfetto/src/base/flags_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/flags_unittest.cc`
- Purpose: minimal verification that a compile-time Perfetto feature flag is readable both at compile time and runtime.
- Important symbols: `PERFETTO_FLAGS(TEST_READ_ONLY_FLAG)`.
- Dependencies/integration/risks/study notes: this is a smoke test for flag plumbing, not feature behavior. It confirms readonly flag exposure semantics only.
