# Research: sources/llvm-project/llvm/test/MC/ARM/align_thumb_2_arm.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/align_thumb_2_arm.s`
- Purpose/config: alignment-padding test when code is assembled as Thumb target but emitted in ARM mode (`.code 32`).
- Key coverage/integration/risk: verifies `.align 3` inserts an ARM `nop`; complements the previous file by checking the opposite code-state transition.
