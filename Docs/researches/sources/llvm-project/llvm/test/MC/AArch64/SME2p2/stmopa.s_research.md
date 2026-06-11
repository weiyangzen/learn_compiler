# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/stmopa.s`
- Purpose: positive encode/decode coverage for `stmopa`.
- Key coverage: byte-source and halfword-source forms, `za?.s` destinations, exact encoding bytes, feature gating, and round-trip disassembly.
- Integration role: signed TMOP accumulator smoke test.
- Risks/study notes: compare with `sutmopa.s` to isolate signed-vs-unsigned opcode fields while operand structure stays fixed.
