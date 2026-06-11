# Research: sources/llvm-project/llvm/unittests/TextAPI/TextStubV2Tests.cpp

Source group: `group-007267-bb1a16ecba2d`
Grouped report: `Docs/researches/groups/group-007267-bb1a16ecba2d_research.md`

## `sources/llvm-project/llvm/unittests/TextAPI/TextStubV2Tests.cpp`
- Purpose: covers `!tapi-tbd-v2` parsing/writing, especially added flags and `undefineds` support compared with V1.
- Important symbols/configuration: `TBDv2Symbols` is the expected export inventory; tests validate `flags` effects (`installapi`, `flat_namespace`, `not_app_extension_safe`), `allowable-clients`, reexports, undefined symbol sections, platform validation, and exact writer output.
- Dependencies/integration: same core TextAPI reader/writer stack as V1, but checks V2 schema spellings such as `allowable-clients` and V2 tag handling.
- Risks/study notes: the tests distinguish “unknown platform” from “invalid platform” (`iosmac`), so parser diagnostics are part of the contract; like V1, formatting and error-column positions are golden-tested.
