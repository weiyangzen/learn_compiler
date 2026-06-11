# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/intel-syntax.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/intel-syntax.s`
Purpose: verifies Intel-syntax input parsing and output-format switching. `.intel_syntax noprefix` source is analyzed once, then printed either in AT&T or Intel syntax depending on `-output-asm-variant`; the metrics remain identical. Risk: formatting normalization, especially immediates and addressing syntax, is exact-match sensitive.
