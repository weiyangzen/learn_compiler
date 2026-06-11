# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-code-props-v3.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-metadata-kernel-code-props-v3.s`
- Purpose: v3 metadata round-trip for low-level kernel code properties.
- Important symbols/config: `.sgpr_count`, `.vgpr_count`, spill counts, segment sizes, alignment, and wavefront size.
- Dependencies: metadata parser/printer for kernel code property fields.
- Integration role: ensures code-property metadata survives parsing exactly, distinct from `.amdhsa_kernel` descriptor directives.
- Risks/study notes: this metadata is descriptive, not the descriptor encoder path; avoid conflating with `.rodata` descriptor byte tests elsewhere.
