# Research: sources/llvm-project/llvm/test/MC/Mips/set-at-noat-bad-syntax.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-at-noat-bad-syntax.s`
Parser negative test for malformed `.set at` / `.set noat` directives. It covers missing `=`, missing register, bad `$` forms, invalid register names/numbers, and trailing junk; this is pure directive grammar hardening.
