# Research: sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Relocations/relocation-specifier.s`
Purpose: broad relocation-specifier matrix for SPARC and SPARC V9. It covers classic `%lo/%hi/%h44/%m44/%l44`, PC-relative `%pc22/%pc10`, V9 `%hix/%lox`, GOTDATA ops, folded absolute `.set` expressions, and TLS LE/IE/LD/GD relocation families; integration role is the main specifier grammar/relocation mapping test; study note: the embedded `FIXME` comments show current printer limitations, so this file also documents known gaps.
