# Research: sources/llvm-project/llvm/test/MC/X86/data-prefix64.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/data-prefix64.s`
Purpose: positive 64-bit-mode check that legal `data16` prefixing of `lgdt` works and disassembles as `lgdtq`. Important symbols/config: prefix byte `0x66` plus 64-bit absolute-address encoding. Integration role: confirms that only `data16`, not `data32`, is accepted in 64-bit mode for this case; risk/study note: targeted complement to `data-prefix-fail.s`.
