# Research: sources/perfetto/src/base/fnv_hash_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/fnv_hash_unittest.cc`
- Purpose: tiny smoke test for FNV hash combination on `StringView`.
- Important symbols: `FnvHasher::Combine`.
- Dependencies/integration/risks/study notes: only checks that two different strings hash differently in one case; collision resistance and cross-type behavior are not exercised here.
