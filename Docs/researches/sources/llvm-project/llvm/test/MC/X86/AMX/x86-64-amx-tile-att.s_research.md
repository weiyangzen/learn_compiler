# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-att.s`
Purpose: large AT&T-syntax encoding suite for AMX tile control and memory instructions. Important instructions are `tilerelease`, `tilezero`, `ldtilecfg`, `sttilecfg`, `tileloadd`, `tileloaddt1`, and `tilestored`; coverage spans RIP-relative, base/index/scale, large displacements, base-less SIB, and repeated forms to stress VEX encodings. Risk: very broad byte-level golden surface, especially around address encoding. Study note: this is the central AMX tile-memory reference in the subset.
