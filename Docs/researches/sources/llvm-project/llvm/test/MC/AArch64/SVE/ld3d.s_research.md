# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d.s`
Positive test for shared `ld3d` forms. It validates range-style disassembly, base loads, `mul vl` offsets, and scalar+scalar `lsl #3`; the integration role is broad MC regression across parser, encoder, and disassembler.
