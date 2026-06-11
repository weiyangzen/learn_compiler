# Research: sources/llvm-project/llvm/test/MC/Hexagon/load-GPRel.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/load-GPRel.s`
Encoding test for GP-relative loads and the shorthand where bare immediates print as `gp+#...`. Key symbols are `memb/memh/memuh/memub/memw/memd` in both explicit `gp+` and implicit forms, checked with `--no-print-imm-hex`; it integrates as parser+printer normalization coverage. Risk is formatter dependence on disassembler spelling; study by comparing each explicit vs implicit pair.
