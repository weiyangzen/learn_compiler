# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx950.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx950.s`
- Purpose: gfx950 descriptor disassembly test for a newer architecture with a slightly different field set, notably `enable_private_segment` instead of some earlier gfx9-only fields. It is not full roundtrip-checked yet (`FIxMe: cmp ...`).
- Dependencies/integration/risk/study notes: Important directives are `.amdhsa_group_segment_fixed_size 163840`, `.amdhsa_accum_offset 4`, and SGPR/VGPR defaults. Residual risk is explicitly documented: reassembly parity is not yet asserted.
