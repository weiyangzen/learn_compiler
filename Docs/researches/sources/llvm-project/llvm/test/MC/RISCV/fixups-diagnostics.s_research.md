# Research: sources/llvm-project/llvm/test/MC/RISCV/fixups-diagnostics.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fixups-diagnostics.s`
- Purpose: negative diagnostics for branch/jump fixup range and alignment failures.
- Important symbols/config: `jal` to a far label must report `fixup value out of range`; `jal`/`blt` to an odd-aligned target must report `fixup value must be 2-byte aligned`.
- Dependencies/integration: exercises assembler-side fixup validation before object emission.
- Risks/study notes: `.byte` and `.space` are used to manufacture misalignment and range overflow deterministically. Good study file for which errors happen before relocation fallback.
