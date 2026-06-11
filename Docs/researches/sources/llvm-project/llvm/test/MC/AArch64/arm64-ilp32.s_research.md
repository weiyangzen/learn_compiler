# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-ilp32.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-ilp32.s`
- Purpose: checks that ordinary code emits ILP32-specific relocations when targeting `aarch64-*_ilp32`.
- Important symbols/configuration: one function `foo`, global object `sizes`; compares `R_AARCH64_P32_ADR_PREL_PG_HI21`/`R_AARCH64_P32_ADD_ABS_LO12_NC` against LP64 relocation names.
- Dependencies/integration role: integration test between codegen-like assembly, object writer, and ABI-specific relocation selection.
- Risks: only tests two relocation kinds in a small real-code snippet.
- Study notes: useful if changing ILP32 ABI plumbing; source instructions stay identical while relocation namespace changes.
