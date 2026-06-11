# Research: sources/llvm-project/llvm/test/MC/RISCV/Ztso.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Ztso.s`
Purpose: validates that `+ztso` is recognized and does not alter instruction printing/selection. Important instructions are `fence iorw, iorw`, `fence.tso`, and `fence.i`; the test explicitly notes ELF flag handling lives elsewhere. Integration role: feature-acceptance smoke test. Risk/study note: because Ztso is mostly declarative here, this protects against accidental parser rejection more than encoding bugs.
