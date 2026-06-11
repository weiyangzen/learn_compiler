# Research: sources/perfetto/src/base/base64_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/base64_unittest.cc`
- Purpose: exhaustive vector-based coverage for base64 correctness and boundary handling.
- Important symbols: large `kPatterns` corpus plus `Encode`/`Decode` tests for canonical strings, random samples, truncated padding forms, and error returns.
- Dependencies/integration/risks/study notes: tests document intended decoder permissiveness (`"Zg"`, `"Zm8"`, etc. are valid). Good study file for exact API contract, especially buffer sizing and invalid-input behavior.
