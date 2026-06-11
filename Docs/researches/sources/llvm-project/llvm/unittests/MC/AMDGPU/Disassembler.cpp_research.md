# Research: sources/llvm-project/llvm/unittests/MC/AMDGPU/Disassembler.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/Disassembler.cpp`
- Purpose: smoke and regression tests for AMDGPU disassembly through both the C disassembler API and direct MC-layer construction.
- Important symbols/configuration: fixed triple `amdgcn--amdpal` and CPU `gfx1030`; tests verify decoding of `s_version UC_VERSION_GFX10`, support multiple `MCDisassembler` instances sharing one `MCContext`, and safe behavior when `UC_VERSION_GFX10` is redefined in the symbol table before disassembler init.
- Dependencies/integration/risk/study notes: integrates target initialization, `TargetRegistry`, `MCContext`, `MCInstPrinter`, and stderr warning capture. The UC-version override case documents intentionally unsupported but non-crashing behavior; it is a narrow regression guard for symbolizer/disassembler initialization side effects.
