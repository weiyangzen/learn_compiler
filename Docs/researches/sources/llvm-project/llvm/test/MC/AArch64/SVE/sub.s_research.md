# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sub.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sub.s`
Positive encode/decode regression for many `sub` forms: unpredicated vector-vector across all widths, predicated tied-destination forms, immediate forms with optional `lsl #8` on `h/s/d`, and legal `movprfx` pairings. The dense byte matrix and round-trip checks make this file central for MC encoder/disassembler stability, but it is also relatively brittle because any alias or pretty-print change touches many exact-byte assertions.
