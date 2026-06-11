# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-psubis.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-psubis.s`
Purpose: tests `psubis` as an alias for prefixed `paddis` with negated immediate or symbol expression. Important configuration is `-mattr=+isa-future-instructions,+prefix-instrs`; important symbol is `target`, whose reference becomes `-target` with `fixup_ppc_imm32`. Integration role: validates alias lowering, sign handling across 32-bit immediate split between prefix/instruction, and special pretty-print aliasing to `plis` when `RA=0`. Risk/study note: symbolic negation is the subtle part; the fixup value itself is negated rather than using a different relocation kind.
