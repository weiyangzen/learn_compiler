# Research: sources/llvm-project/llvm/test/MC/ARM/pcrel-thumb-ldr2-relocs.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/pcrel-thumb-ldr2-relocs.s`
Thumb-only relocation test for `ldrh`, `ldrsb`, and `ldrsh` literal loads, all expected to use `R_ARM_THM_PC12`. It checks several addend patterns (`foo1`, `foo1+8`, `foo2-8`) and validates objdump’s PC-relative display. This is the Thumb sibling of the ARM imm8 literal test, focused on the T2 literal encoding family.
