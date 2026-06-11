# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/lit.local.cfg

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/ARM_AArch64/lit.local.cfg`
Purpose: target gate for this test directory. The only configuration symbol is `config.root.targets`; tests are marked unsupported unless both `"ARM"` and `"AArch64"` are enabled. Integration role is purely lit scheduling, preventing ARM/AArch64-specific Mach-O tests from running on builds without those backends. Risk is minimal, but the condition is conjunctive, so either backend missing disables the whole subtree.
