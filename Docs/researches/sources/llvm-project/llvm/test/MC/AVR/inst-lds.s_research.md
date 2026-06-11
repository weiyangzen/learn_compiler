# Research: sources/llvm-project/llvm/test/MC/AVR/inst-lds.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-lds.s`
Covers the full 4-byte `lds` with numeric and symbolic addresses under `-mattr=sram`. Key integration point is standard `R_AVR_16` relocation emission; study note is the contrast with tinyencoding, which uses a different relocation kind and shorter encoding.
