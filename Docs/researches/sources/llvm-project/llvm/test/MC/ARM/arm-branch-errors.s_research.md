# Research: sources/llvm-project/llvm/test/MC/ARM/arm-branch-errors.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-branch-errors.s`
- Purpose/config: negative ARM-mode branch test for misaligned immediates such as `b #2`, `bl #2`, and `beq #2`.
- Key coverage/integration/risk: validates multi-note diagnostics distinguishing invalid ARM operands from Thumb-only requirements; mainly a frontend diagnostic-quality guard.
