# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-beq-fixup.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-beq-fixup.s`
Purpose: verifies `beq.w` relocations against ARM- and Thumb-state function symbols, internal and global. Important symbols are `thumb_caller`, `internal_arm_fn`, `global_arm_fn`, `internal_thumb_fn`, and `global_thumb_fn`; only three relocations remain because the internal Thumb target can be resolved locally. Study note: this is about fixup kind stability (`R_ARM_THM_JUMP19`) across target-state combinations.
