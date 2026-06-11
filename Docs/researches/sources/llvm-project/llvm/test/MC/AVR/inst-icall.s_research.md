# Research: sources/llvm-project/llvm/test/MC/AVR/inst-icall.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-icall.s`
AVR MC regression for `icall` when `-mattr=ijmpcall` is enabled. It checks exact encoding `[0x09,0x95]` and round-trip disassembly via `llvm-objdump`; integration point is feature-gated indirect call support, with risk mainly around feature gating or opcode-table regressions.
