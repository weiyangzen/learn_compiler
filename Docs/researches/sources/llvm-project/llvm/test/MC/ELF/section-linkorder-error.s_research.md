# Research: sources/llvm-project/llvm/test/MC/ELF/section-linkorder-error.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-linkorder-error.s`
Negative coverage for link-order sections `"ao"`: missing linked-to symbol, numeric linked-to token, and symbols not associated with a section are all rejected. It defines the validation rules for `SHF_LINK_ORDER`.
