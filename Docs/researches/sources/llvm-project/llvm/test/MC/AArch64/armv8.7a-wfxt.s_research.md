# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-wfxt.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-wfxt.s`
Minimal feature test for wait-for-event/interrupt with timeout instructions `wfet` and `wfit`. It only checks encoding under `+wfxt` or `+v8.7a` and missing-feature errors otherwise. This is a pure gating regression.
