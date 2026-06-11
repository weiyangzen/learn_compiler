# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mla.s`
Purpose: positive encoding/disassembly coverage for `mla` lane forms on `.h/.s/.d`, plus legal plain `movprfx` prefixing. Integration role is opcode coverage for lane-indexed multiply-accumulate. Study note: only indexed forms are tested here; this file documents the legal max lane indices `7`, `3`, and `1` for `h/s/d`.
