# Research: sources/llvm-project/llvm/test/MC/ARM/arm_fixups.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm_fixups.s`
Purpose: validates textual fixup annotations emitted by `--show-encoding` for branches, `movw/movt`, and modified-immediate expressions in little- and big-endian A32. Important symbols/config: `_printf`, `_foo`, `fred`, `L1-L2`, `fixup_arm_uncondbl`, `fixup_arm_movw_lo16`, `fixup_arm_movt_hi16`, `fixup_arm_mod_imm`; integration role: tests assembler fixup kind selection and endian-aware printed byte ordering; risk/study note: this is binary-tooling-relevant because it asserts relocation/fixup classification, not just instruction parse success.
