# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/sd.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/sd.s`
- Purpose/coverage: object/disassembly test that the MIPS1 `s.d` alias is accepted and lowered into two `swc1` stores, with endian-dependent order.
- Integration/risk/study notes: depends on `llvm-objdump` output, not assembler text alone; useful ABI note is that doubleword FP store aliasing on older ISAs is implemented as paired singleword stores.
