# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitsel.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitsel.s`
Single-instruction smoke test for `vbitsel.v`, verifying both textual round-trip and one concrete encoding. Risk: this is minimal coverage for a 4-operand instruction, so operand-order regressions outside this exact sample would need broader tests elsewhere.
