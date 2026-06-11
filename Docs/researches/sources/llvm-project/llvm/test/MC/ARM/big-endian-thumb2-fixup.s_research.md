# Research: sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb2-fixup.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb2-fixup.s`
- Purpose: big-endian object checks for Thumb2-specific fixups and immediate encoding.
- Important symbols/config: `thumbeb-eabi`; covers T32 `movw`, `movt`, wide conditional/unconditional branches, and a shifted-operand immediate case (`fixup_t2_so_imm` via `.equ val,0x37373737`).
- Dependencies/integration: exercises T32 fixup emission paths that differ from both ARM and narrow Thumb.
- Risks/study notes: the `ldst_precel_12`/`adr_pcrel_12` sections have no explicit `CHECK` lines, so this file is weaker there than its ARM counterpart; likely intended to catch assembly failures more than bytes for those cases.
