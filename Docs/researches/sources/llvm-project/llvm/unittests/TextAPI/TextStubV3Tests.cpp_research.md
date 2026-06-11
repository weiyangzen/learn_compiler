# Research: sources/llvm-project/llvm/unittests/TextAPI/TextStubV3Tests.cpp

Source group: `group-007267-bb1a16ecba2d`
Grouped report: `Docs/researches/groups/group-007267-bb1a16ecba2d_research.md`

## `sources/llvm-project/llvm/unittests/TextAPI/TextStubV3Tests.cpp`
- Purpose: exercises `!tapi-tbd-v3`, which adds UUIDs, inline documents, platform expansion behavior, more platform variants, and interface equality semantics.
- Important symbols/configuration: `TBDv3Symbols`, multi-document parsing via `documents()`, round-trip tests for many platform spellings (`maccatalyst`, `zippered`, simulator inference), `checkEqualityOnTransform()`-based equality/inequality checks, and `SkipUnknownTriples` coverage that filters unknown architectures during parse.
- Dependencies/integration: uses the same TextAPI core types plus shared helpers; this file is the richest integration test for `InterfaceFile` structure, document nesting, symbol aggregation, and target/platform normalization.
- Risks/study notes: platform interpretation depends on both platform string and architecture, so simulator-vs-device behavior is codified here; equality tests imply `InterfaceFile` comparisons intentionally ignore path identity but include semantic fields and inline documents.
