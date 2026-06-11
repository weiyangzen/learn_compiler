# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqsub-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqsub-diagnostics.s`
Large negative test for `sqsub`; it is the saturating-subtract mirror of `sqadd-diagnostics.s`, covering bad registers, bad kind qualifiers, width mismatches, element-size-dependent immediate encoding rules, and both predicated/unpredicated `movprfx` hazards. It anchors the same immediate-folding model as `sqadd`.
