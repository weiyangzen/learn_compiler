# Research: sources/llvm-project/llvm/test/MC/Xtensa/Relocations/fixups.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Relocations/fixups.s`
This file checks resolved local Xtensa fixups, both in verbose `--show-encoding` output and final disassembly. Important fixup kinds are `fixup_xtensa_branch_6/8/12`, `fixup_xtensa_call_18`, `fixup_xtensa_jump_18`, `fixup_xtensa_l32r_16`, and `fixup_xtensa_loop_8`. Integration role: end-to-end fixup application for in-object references. Study note: it is the best concrete map from instruction family to fixup kind in the Xtensa backend.
