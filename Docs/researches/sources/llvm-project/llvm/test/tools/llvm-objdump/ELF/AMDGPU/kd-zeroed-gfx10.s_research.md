# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx10.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AMDGPU/kd-zeroed-gfx10.s`
- Purpose: Tests disassembly of an all-zero-ish gfx10 kernel descriptor authored via directives, while noting that the assembler still sets `FWD_PROGRESS` in bytes, so raw bytes are not entirely zero. It checks both section bytes and normalized directive disassembly.
- Dependencies/integration/risk/study notes: Important risk is documented inline: source-level zero directives do not produce the same bytes as fully raw-zeroed data on gfx10. This file is a good warning that assembler defaults can leak into supposedly “zeroed” descriptors.
