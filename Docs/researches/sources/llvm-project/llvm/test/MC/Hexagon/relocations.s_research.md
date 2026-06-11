# Research: sources/llvm-project/llvm/test/MC/Hexagon/relocations.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/relocations.s`
Comprehensive Hexagon relocation matrix test spanning PC-relative branches, extended forms, GOT/TLS/GD/IE/LD variants, PLT, and split-immediate cases. Important structure is one labeled snippet per relocation kind, checked only via `llvm-objdump -r`; it integrates as the broadest relocation contract in this subset. Risk is maintenance burden and omission blindness; study by relocation family rather than file order.
