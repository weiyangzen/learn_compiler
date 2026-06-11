# Research: sources/llvm-project/llvm/test/MC/ELF/dwarf-file0.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/dwarf-file0.s`
Shows that `.file 0` is a DWARF v5 feature and upgrades older requested versions to v5 behavior; the re-emitted assembly preserves `.file 0` while suppressing redundant copies. It is a version-policy test for file-table numbering semantics.
