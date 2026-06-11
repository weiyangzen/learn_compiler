# Research: sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-bcc-imm.s`
- Purpose/config/deps/integration: Large lowering matrix for immediate compare branch pseudos: `beql/bnel`, signed and unsigned `blt/ble/bge/bgt`, and the likely forms. It verifies immediate materialization into `$1` via `addiu`/`ori`/`lui`, compare lowering through `slt`/`sltu`, and branch fixups of kind `fixup_Mips_PC16`.
- Risks/study notes: The exact instruction selection at 16-bit boundaries is deliberately frozen here, so optimizer or macro heuristics will create wide churn. This file is the best compact map of how LLVM turns compare-with-immediate branch syntax into real MIPS compare plus branch sequences.
