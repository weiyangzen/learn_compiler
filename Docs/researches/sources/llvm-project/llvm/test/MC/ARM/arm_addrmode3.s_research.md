# Research: sources/llvm-project/llvm/test/MC/ARM/arm_addrmode3.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm_addrmode3.s`
Purpose: focused encoding test for Addressing Mode 3 post-indexed forms used by signed byte/halfword and halfword-transfer instructions. Important config: `ldrsbt/ldrsht/ldrht/strht` on `cortex-a8`; integration role: complements `arm_addrmode2.s` for the separate halfword/signed-transfer encoding space; study note: small file, high signal for mode-3 post-index byte layout.
