# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-note-gnu-property.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/AArch64/aarch64-note-gnu-property.s`
- Purpose/integration: verifies generic AArch64 GNU property note decoding for `GNU_PROPERTY_AARCH64_FEATURE_1_AND` in both readobj and readelf output paths.
- Key/risk/study: the note payload is type `0xc0000000`, size `4`, value `7`, expecting the pretty-printed feature set `BTI, PAC, GCS`; this is a narrow smoke test for feature-bit rendering and should be read alongside the separate PAuth-specific test.
