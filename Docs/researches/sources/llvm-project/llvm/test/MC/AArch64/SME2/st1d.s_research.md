# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/st1d.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/st1d.s`
Purpose: positive coverage for `st1d` stores.
Important symbols/configuration: same structural matrix as `st1b`, but register-offset addressing explicitly uses `lsl #3`, matching element width.
Dependencies/integration: validates width-scaled addressing syntax and encoding for `.d` stores.
Risks/study notes: useful comparison point with `st1h`/`st1w` because only the shift amount and opcode fields should vary materially.
