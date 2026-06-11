# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersectvl-32-intel.s`
- Purpose: Intel-syntax counterpart for 32-bit AVX-512VL VP2INTERSECT.
- Important configuration: uses Intel typed operands like `ymmword ptr`/`dword ptr`/`qword ptr`, keeping broadcast factors explicit.
- Dependencies/integration: Intel parser plus VL EVEX encoder.
- Integration role: confirms operand-order and memory-type parsing for VL VP2INTERSECT in 32-bit mode.
- Risks/study notes: this file is especially useful for understanding how LLVM distinguishes full-vector memory operands from scalar-broadcast memory operands in Intel syntax.
