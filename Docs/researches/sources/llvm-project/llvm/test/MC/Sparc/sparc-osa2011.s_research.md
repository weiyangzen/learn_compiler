# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-osa2011.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-osa2011.s`
Purpose: feature-gated OSA2011 instruction coverage. It spans word/xword conditional branches (`cwb*`, `cxb*`) in reg/reg and reg/imm forms, floating multiply-add extensions (`fpmaddx`, `fpmaddxhi`), and `pause`; risk is large condition-code surface area with closely related encodings.
