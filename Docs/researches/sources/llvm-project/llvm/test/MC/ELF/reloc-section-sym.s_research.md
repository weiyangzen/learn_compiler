# Research: sources/llvm-project/llvm/test/MC/ELF/reloc-section-sym.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/reloc-section-sym.s`
Validates `--reloc-section-sym` modes `all`, `internal`, and `none`, plus `--save-temp-labels`, affecting whether relocations reference section symbols or local symbols. It is the main policy test for relocation target canonicalization.
