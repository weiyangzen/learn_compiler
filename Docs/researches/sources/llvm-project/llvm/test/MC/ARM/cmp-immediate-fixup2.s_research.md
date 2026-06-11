# Research: sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup2.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup2.s`
- Purpose: companion positive regression folding a raw label difference into zero.
- Important symbols/config: `cmp r2, #(l2 - l1)` with adjacent labels; disassembly expectation is `cmp r2, #0`.
- Dependencies/integration: same expression-folding path as the prior file, without shift/add decoration.
- Risks/study notes: isolates the simplest successful subtraction case, which helps bisect failures between subtraction handling and later arithmetic transforms.
