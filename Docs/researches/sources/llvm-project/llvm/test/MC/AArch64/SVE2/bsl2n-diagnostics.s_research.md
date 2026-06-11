# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl2n-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bsl2n-diagnostics.s`
Negative diagnostics for `bsl2n`, again validating width uniformity, destination/source tie, and predicated-MOVPRFX rejection. The redundancy is intentional to catch per-mnemonic table drift.
