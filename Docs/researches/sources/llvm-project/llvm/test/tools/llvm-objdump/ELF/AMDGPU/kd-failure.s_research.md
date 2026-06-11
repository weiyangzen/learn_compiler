# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-failure.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-failure.s`
- Purpose: Negative AMDGPU KD test that constructs a malformed 64-byte kernel descriptor by hand, then round-trips objdump output back through the assembler. One reserved-byte field is intentionally nonzero.
- Dependencies/integration/risk/study notes: Important symbols are `my_kernel.kd` with `.type @object` and `.size 64`; the file documents descriptor field layout in comments. This is a strong study reference for raw descriptor layout and reserved-byte validation behavior.
