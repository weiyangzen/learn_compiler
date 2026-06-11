# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fsub-diagnostics.s`
Negative validation for `fsub` tile update forms. It checks the same operand families as `fadd-diagnostics.s`: legal matrix suffixes, selector register range, immediate offset bounds, and `vgx2`/`vgx4` vector-list shape constraints. Risk is overlapping failure precedence: some cases labeled as offset tests actually confirm suffix-validation ordering first.
