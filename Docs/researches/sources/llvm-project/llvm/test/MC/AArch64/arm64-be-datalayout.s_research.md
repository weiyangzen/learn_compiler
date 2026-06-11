# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-be-datalayout.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-be-datalayout.s`
- Purpose: validates big-endian object emission for `.xword` data on `aarch64_be`.
- Important symbols/configuration: `RUN` pipes object output through `llvm-readobj --section-data`; symbol `foo` emits one `.xword 0x123456789abcde`.
- Dependencies/integration role: tests MC object writer byte order rather than instruction encoding.
- Risks: minimal single-sample coverage; only demonstrates section data endianness, not instruction stream endianness.
- Study notes: useful sanity check that BE targets serialize 64-bit constants as `00 12 34 56 78 9A BC DE`.
