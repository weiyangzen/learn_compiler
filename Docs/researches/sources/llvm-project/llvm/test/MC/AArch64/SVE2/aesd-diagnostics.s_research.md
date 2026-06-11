# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd-diagnostics.s`
Negative diagnostics for SVE AES decrypt round `aesd`, requiring destination/source 1 register equality, `.b` element width only, and no preceding MOVPRFX. It specifically tests `+sve2-aes`, so it also exercises extension-specific parser tables.
