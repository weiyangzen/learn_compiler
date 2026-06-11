# Research: sources/llvm-project/llvm/test/MC/AArch64/rprfm.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/rprfm.s`
Purpose: exhaustive encoding/disassembly test for `rprfm`, including alias overlap with `prfm`.
Important symbols/configuration: enumerates immediate values `#0`..`#63` and all addressing-form aliases via `prfm #24..#31, [...]`.
Dependencies/integration: stresses decode preference rules: assembly may accept `prfm` aliases, but disassembly must prefer `rprfm`.
Risks/study notes: large table-driven test; best study value is the mapping between addressing mode bits and printed `rprfm` immediate class names (`pldkeep`, `pstkeep`, `pldstrm`, `pststrm`).
