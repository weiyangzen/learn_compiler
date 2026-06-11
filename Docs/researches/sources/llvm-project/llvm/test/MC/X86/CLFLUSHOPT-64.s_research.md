# Research: sources/llvm-project/llvm/test/MC/X86/CLFLUSHOPT-64.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CLFLUSHOPT-64.s`
- Purpose: 64-bit `clflushopt` encoding test.
- Important symbols/config: Uses absolute disp32, base, base+index, and signed disp8 forms in x86-64 mode.
- Dependencies: x86-64 addressing encoder and `clflushopt` opcode support.
- Integration role: Confirms 64-bit address-form lowering for this memory-only cache instruction.
- Risks: Very narrow scope; no high-register base/index coverage.
- Study notes: Good reference for disp8 `-64` handling on a simple non-VEX memory op.
