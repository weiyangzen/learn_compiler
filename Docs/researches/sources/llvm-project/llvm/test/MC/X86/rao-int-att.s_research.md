# Research: sources/llvm-project/llvm/test/MC/X86/rao-int-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/rao-int-att.s`
Purpose: 32-bit AT&T coverage for RAO-INT memory ops `aaddl/aandl/aorl/axorl` over varied memory addressing. Important values: large displacements, negative displacements, and different mandatory prefixes distinguishing the four mnemonics. Integration role: verifies the instruction family’s shared opcode with prefix-selected semantics; risk is mnemonic-to-prefix mixups.
