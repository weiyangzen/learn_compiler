# Research: sources/llvm-project/llvm/test/MC/PowerPC/tls-le-v2-abi.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/tls-le-v2-abi.s`
Purpose: ELFv2 local-exec TLS counterpart to the previous file, covering all `@tprel` modifier families and both code/data relocations. Important functions are `short_offset_ds`, `short_offset`, `medium_offset`, `medium_not_adjusted`, `large_offset`, and `not_adjusted`; TLS object `i` plus data object `j` drive `R_PPC64_TPREL64` in `.data`. Integration role: matrix test for TPREL relocation selection on D-form, DS-form, 32-bit and 64-bit synthesized offsets. Risk/study note: this and the LD-v2 file together define the supported LE/LD operand vocabulary.
