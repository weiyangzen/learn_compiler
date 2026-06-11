# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fexpa-diagnostics.s`
- Negative test for `fexpa`, the exponent-lookup instruction.
- Rejects invalid element widths (`.b`, mismatched destination/source widths) and forbids use immediately after `movprfx`.
- Important integration detail: unlike many arithmetic ops, this one is specifically incompatible with `movprfx`, and the diagnostic text codifies that rule.
