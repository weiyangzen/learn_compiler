# Research: sources/llvm-project/llvm/test/MC/ARM/CheckDataSymbol.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/CheckDataSymbol.s`
- Purpose/config: object-symbol test showing that data emitted after code (`nop` followed by `.zero 4`) creates a local `$d` symbol at offset `0x4`.
- Key coverage/integration/risk: protects MC symbolization of mixed code/data regions in `.text`, which downstream tools use for disassembly heuristics.
