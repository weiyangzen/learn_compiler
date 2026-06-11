# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-align.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-align.s`
Purpose: broad test of alignment padding and `R_LARCH_ALIGN` emission rules under `+/-relax`. It covers ignored small alignments, max-skip limits, explicit fill values, multi-section behavior, and symbolic `R_LARCH_ALIGN` payloads like `.Lla-relax-align0`. Role: primary regression for LoongArch alignment-relocation policy. Study note: it mirrors GNU assembler behavior for explicit fill, which is an interoperability constraint.
