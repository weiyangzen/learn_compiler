# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-same-section.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-ldrd-same-section.s`
Same-section counterpart showing `ldrd` offsets can be fully resolved in ARM and Thumb with no relocations. Key symbols are `baz`, `label`, `foo`, and `bar`, arranged to exercise both forward and backward PC-relative offsets. It is useful for understanding when MC can fold `ldrd` literals locally instead of emitting fixups.
