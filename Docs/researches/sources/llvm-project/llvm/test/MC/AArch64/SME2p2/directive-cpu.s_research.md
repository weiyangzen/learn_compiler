# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/directive-cpu.s`
- Purpose: positive `.cpu` feature-enablement test.
- Key coverage: `generic+sme2p2`, `generic+sme-tmop`, and `generic+sme-mop4` must assemble representative instructions.
- Integration role: minimal smoke test for CPU-string feature parsing.
- Risks/study notes: if feature aliases change, this file is one of the first places likely to fail.
