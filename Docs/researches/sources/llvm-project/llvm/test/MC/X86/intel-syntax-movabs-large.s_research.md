# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-movabs-large.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-movabs-large.s`
Purpose: verify Intel `mov` to/from absolute memory selects `movabs` only when the address cannot be represented as a sign-extended 32-bit absolute. Important symbols/config: large `0x1234567890` addresses that must use `a0/a1/a2/a3`-style `movabs`, smaller `0x12345678` addresses that must remain normal ModRM absolute, and threshold/sign-extension tests around `0x80000000`. Integration role: checks parser/encoder decision logic for one of the trickier Intel-syntax special cases; risk/study note: directly relevant to binary compatibility and code size.
