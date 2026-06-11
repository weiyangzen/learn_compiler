# Research: sources/llvm-project/llvm/test/MC/Mips/user-macro-argument-separation.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/user-macro-argument-separation.s`
Parser test for user-defined macro argument separation when arguments are whitespace-delimited rather than comma-delimited, including unary `~`, binary `+`, and parentheses. The macro `EX2` deliberately swaps argument roles, making this a targeted test of expression tokenization and macro argument boundaries.
