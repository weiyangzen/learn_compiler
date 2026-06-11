# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmax-diagnostics.s`
- Negative test for `fmax`, covering both immediate and register forms.
- Immediate form only accepts exactly `0.0` or `1.0`; the file also checks tied operands, width mismatches, and invalid restricted predicates.
- Study note: this file shows LLVM compares the literal value semantically, not just textual spelling, because near-equal decimals are rejected.
