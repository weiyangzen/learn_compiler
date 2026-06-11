# Research: sources/llvm-project/llvm/test/MC/SystemZ/machine-directive.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/machine-directive.s`
Validates `.machine push/pop` state stacking and CPU-level feature gating: vector instruction `vgbm` should fail outside `z13`, pass inside a pushed `z13` context, fail again after switching to `zEC12`, and pass once the prior state is restored. Dependencies are assembler CPU-feature state handling and `FileCheck`. Study note: this is a focused state-machine test for target feature scoping, not encoding correctness.
