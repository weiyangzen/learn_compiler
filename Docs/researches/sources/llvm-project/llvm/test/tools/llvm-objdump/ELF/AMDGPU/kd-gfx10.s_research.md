# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx10.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-gfx10.s`
- Purpose: Multi-part roundtrip disassembly tests for gfx10 AMDHSA kernel descriptors, varying wavefront size and shared VGPR count. Each subfile assembles a descriptor, disassembles it as directives, reassembles, and compares objects.
- Dependencies/integration/risk/study notes: Important fields include `.amdhsa_shared_vgpr_count`, `.amdhsa_wavefront_size32`, `.amdhsa_forward_progress`, and SGPR/VGPR counts. Study note: the expected text effectively documents the normalized disassembler view of defaulted descriptor bits.
