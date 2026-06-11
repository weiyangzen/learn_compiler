# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-raw.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-raw.s`
- Purpose: Raw-byte AMDGPU kernel descriptor consisting of literal zeroed fields, used as a baseline for disassembler output and for comparison with directive-authored zeroed descriptors. It disassembles `my_kernel.kd` and reassembles only the printed directives.
- Dependencies/integration/risk/study notes: Important symbols are `.type my_kernel.kd, @object` and `.size 64`; comments document the descriptor’s field ordering. Integration role is as the “ground truth” zero-byte corpus, independent of assembler policy defaults.
