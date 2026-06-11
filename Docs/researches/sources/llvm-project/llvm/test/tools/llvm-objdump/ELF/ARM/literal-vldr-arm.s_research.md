# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-arm.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/literal-vldr-arm.s`
Purpose: tests ARM `vldr` and `vldr.16` literal-address comments, including FP16 encodings gated by `--mattr=+fullfp16`. Key anchors are `foo/foo2/bar/bar2` halfword data labels and counterexamples using register-based addressing. Integration role is floating-point load operand annotation; risk is FP16 mode gating and halfword-address comment correctness.
