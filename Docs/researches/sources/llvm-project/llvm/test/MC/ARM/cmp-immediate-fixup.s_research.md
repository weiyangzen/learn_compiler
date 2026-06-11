# Research: sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup.s`
- Purpose: positive regression for PR18931 showing local-label differences can fold into a `cmp` immediate.
- Important symbols/config: `cmp r2, #(l2 - l1 + 4) >> 2` with adjacent `l1`/`l2`; disassembly must show `cmp r2, #1`.
- Dependencies/integration: validates assembler constant folding through label arithmetic into a legal ARM immediate.
- Risks/study notes: minimal but important proof that local symbolic arithmetic should not force relocations when fully resolvable.
