# Research: sources/llvm-project/llvm/test/MC/AArch64/darwin-reloc-addsubimm.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/darwin-reloc-addsubimm.s`
Purpose: checks Darwin relocation handling for `add ... _data@pageoff` and shifted pageoff immediates. Key relocation is `ARM64_RELOC_PAGEOFF12`; integration is Mach-O add/sub immediate fixup lowering, with risk around `lsl #12` being treated differently from plain pageoff.
