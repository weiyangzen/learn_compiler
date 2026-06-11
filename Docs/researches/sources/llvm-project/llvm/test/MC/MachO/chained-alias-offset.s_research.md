# Research: sources/llvm-project/llvm/test/MC/MachO/chained-alias-offset.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/chained-alias-offset.s`
Purpose: verifies chained aliases preserve offsets through symbol values. `l_b = l_a + 1` and `l_c = l_b` should both end up at value `0x1`, while `l_a` remains `0x0`. Study note: this is a pure symbol-resolution test, not relocation emission.
