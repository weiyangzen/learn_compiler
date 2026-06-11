# Research: sources/llvm-project/llvm/test/MC/Mips/module-softfloat.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/module-softfloat.s`
- Purpose/coverage: simple `.module softfloat` test asserting emitted assembly shows `.module softfloat` and `.MIPS.abiflags` reports `FP ABI: Soft float` with `CPR1 size: 0`.
- Notes: This is a compact ABI metadata regression. Its value is mostly at the assembler state/ABI flag layer, not instruction encoding.
