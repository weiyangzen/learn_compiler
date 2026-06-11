# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mtetc-diagnostics.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mtetc-diagnostics.s`
- Purpose: negative diagnostics for `FEAT_MTETC` data-cache ops.
- Important symbols/configuration: invalid missing-register forms of `dc zgbva` and `dc gbva`; separate checks for operand error and missing-feature error.
- Dependencies: two runs, one with `-mattr=+mtetc` to isolate operand diagnostics and one without to check “requires: mtetc”.
- Integration role: ensures MC emits the right failure reason depending on whether syntax or feature gating is the blocker.
- Risks/study notes: parser-error text is brittle; no positive encoding coverage here.
