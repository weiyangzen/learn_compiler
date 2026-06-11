# Research: sources/llvm-project/llvm/test/MC/RISCV/hilo-constaddr-expr.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/hilo-constaddr-expr.s`
- Purpose: rejects `%hi/%lo` over non-relocatable label-difference expressions when relocatable pairs would be required.
- Important symbols/config: with `+relax`, `%hi(tmp3-tmp1)` and `%lo(tmp3-tmp1)` must error as `expected relocatable expression`; with `-relax`, the file demonstrates plain constant materialization in disassembly for those resolved differences.
- Dependencies/integration: exercises the boundary between constant folding and relocatable-expression requirements in hi/lo fixup creation.
- Risks/study notes: this is a subtle assembler rule. The same arithmetic can be acceptable when fully folded but invalid when the relocation model needs symbolic pairing.
