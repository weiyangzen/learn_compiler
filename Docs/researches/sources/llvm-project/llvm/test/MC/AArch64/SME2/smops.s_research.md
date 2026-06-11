# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smops.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smops.s`
- Purpose: positive MC regression for `smops` encoding/disassembly.
- Key configuration: same test harness pattern as `smopa.s`, gated by `+sme2`.
- Coverage: `za[0-3].s` destinations, `p0..p7/m` predicate operands, and `.h` vector sources across low and high register numbers. The checked encodings differ from `smopa`, so this file anchors a separate opcode family.
- Dependencies/integration: end-to-end assembler/objdump coverage for the `smops` SME2 instruction.
- Risks/study notes: structurally similar to `smopa.s`; the main regression value is opcode differentiation, not syntax differentiation.
