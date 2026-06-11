# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/int64min.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/int64min.td`
Purpose: regression for matching and rendering the signed 64-bit minimum literal `0x8000000000000000`. `ANDI` must use full-width constant encodings in both matcher and renderer; risk is sign/overflow mishandling or accidental narrowing to 32-bit paths.
