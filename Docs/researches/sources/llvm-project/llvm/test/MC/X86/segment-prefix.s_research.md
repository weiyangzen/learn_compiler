# Research: sources/llvm-project/llvm/test/MC/X86/segment-prefix.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/segment-prefix.s`
Purpose: verifies explicit segment prefixes on string output instructions survive to object code in long mode. Important symbols: `cs/ds/es/fs/gs/ss outsl/outsw` inside `foo`. Integration role: printer/disassembler fidelity for unusual but legal segment-prefixed string ops; risk is prefix elision or canonicalization loss.
