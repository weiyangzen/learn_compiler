# Research: sources/perfetto/test/sanitizers/BUILD.gn

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/sanitizers/BUILD.gn`
- Purpose: GN target wiring for sanitizer smoke tests.
- Important configuration: `source_set("unittests")`, `testonly = true`, single source `sanitizers_unittest.cc`.
- Dependencies/integration: links `../../gn:default_deps` and `../../gn:gtest_and_gmock`; intended to be included in broader test builds rather than as a standalone executable.
- Risks/study notes: no sanitizer-specific build flags are set here, so effectiveness depends entirely on toolchain/build configuration upstream.
