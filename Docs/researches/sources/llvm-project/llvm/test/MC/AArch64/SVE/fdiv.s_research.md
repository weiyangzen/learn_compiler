# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fdiv.s`
- Positive encoding/disassembly coverage for predicated `fdiv` in `.h/.s/.d` forms.
- Standard MC test matrix verifies SVE/SME gating, round-trip disassembly, and `<unknown>` output without SVE; `movprfx` compatibility is also asserted.
- Integration role is locking down tied-operand arithmetic opcode emission.
