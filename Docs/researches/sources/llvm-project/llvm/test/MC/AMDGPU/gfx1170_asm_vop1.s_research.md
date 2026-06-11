# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1170_asm_vop1.s`
Real-true16/disassembly-checked companion to the previous file, adding `.l/.h` distinctions for packed source selection and round-trip verification via `%extract-encodings | llvm-mc -disassemble`. It is the authoritative visible test for how gfx1170 VOP1 FP8/BF8 ops should print and re-disassemble under true16-aware syntax.
