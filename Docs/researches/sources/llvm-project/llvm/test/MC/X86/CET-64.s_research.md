# Research: sources/llvm-project/llvm/test/MC/X86/CET-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CET-64.s`
- Purpose: 64-bit CET encoding regression test.
- Important symbols/config: Adds `incsspq`, `rdsspq`, `wrssq`, `wrussq` alongside 32-bit-width variants in x86-64 mode.
- Dependencies: x86-64 register-extension handling plus CET opcode tables.
- Integration role: Confirms 64-bit mode support for shadow-stack instructions, especially width-specific GPR targets and memory-store encodings.
- Risks: No semantic validation of CET mode restrictions; only encoding bytes are checked.
- Study notes: `%r13d` and `%r15` are used to exercise extension bits on both read and write shadow-stack operations.
