# Research: sources/llvm-project/llvm/test/MC/AMDGPU/ds-gfx9.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/ds-gfx9.s`
Purpose: positive/negative coverage for DS instructions introduced on GFX9. Important symbols are `ds_read_addtid_b32`, D16 read/write forms, and checks that `tonga` rejects them as unsupported. Dependencies are GPU feature predicates and opcode encoders for new DS opcodes. Integration role: ensures new LDS operations are exposed only on the correct ISA generation and retain stable encodings. Risks/study notes: narrow file, but useful as the minimal generation gate for these opcodes.
