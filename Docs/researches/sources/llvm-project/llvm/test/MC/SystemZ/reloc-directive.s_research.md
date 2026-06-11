# Research: sources/llvm-project/llvm/test/MC/SystemZ/reloc-directive.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/reloc-directive.s`
Tests explicit `.reloc` assembly printing and emitted ELF relocation records for SystemZ, including native `R_390_*` names and `BFD_RELOC_*` aliases. Dependencies are `.reloc` directive parsing, symbol/addend expression handling, and object writer relocation emission; integration role is keeping manual relocation injection stable for toolchain consumers. Risk/study note: relocation offsets are instruction-stream-position dependent, so unrelated layout changes can break checks.
