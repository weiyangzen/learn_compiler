# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnb-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/addhnb-diagnostics.s`
Negative diagnostics for `addhnb`, which narrows the high half of widened additions. It rejects all same-width operand spellings, proving operands must be one width larger than the destination, and also checks MOVPRFX incompatibility.
