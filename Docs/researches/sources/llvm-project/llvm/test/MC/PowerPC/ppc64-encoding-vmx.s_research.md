# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-vmx.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-vmx.s`
- Purpose: broad VMX/Altivec encoding regression, extended with later ISA additions including Power9 vector and decimal instructions.
- Important symbols/config: organized by facility: storage access, permute/formatting, integer arithmetic, compares, logical ops, shifts/rotates, floating-point vector ops, VSCR moves, and Power9 extras like `vcmpne*`, extract/insert, count-trailing-zero, parity, decimal BCD vector instructions.
- Dependencies/integration: depends on the PowerPC MC parser/printer/opcode tables for classic VMX plus newer ISA revisions, and on endian-correct byte serialization under both PPC64 and PPC64LE.
- Integration role: this is a cornerstone regression file for the vector instruction surface, combining legacy Altivec, crypto assists (`vcipher*`, `vsbox`, `vpmsum*`), SHA assists, and Power9 vector integer/decimal features in one place.
- Risks: several visible maintenance scars: `vpopcntd` is disabled with `BCHECK-*` comments rather than active checks, and there is mixed-era coverage in one monolithic file, which can make failures harder to localize. Manual byte listings are also brittle.
- Study notes: this file shows common encoding conventions cleanly: dotted compare forms usually toggle a bit in the same opcode family, LE output is byte-reversed, and newer Power9 instructions tend to cluster in later dedicated subsections.
