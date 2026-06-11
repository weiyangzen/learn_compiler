# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/st1h.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/st1h.s`
Purpose: positive tests for halfword `st1h`.
Important symbols/configuration: same 2-vector/4-vector and register-offset/VL-immediate coverage; register offset uses `lsl #1`.
Dependencies/integration: MC parser/printer coverage for SME2 memory ops with `.h` scaling.
Risks/study notes: one `RUN:` line has slightly tight spacing before `FileCheck`, but the intent is the same standard harness.
