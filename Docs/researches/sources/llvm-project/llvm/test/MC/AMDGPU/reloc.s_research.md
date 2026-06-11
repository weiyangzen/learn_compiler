# Research: sources/llvm-project/llvm/test/MC/AMDGPU/reloc.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/reloc.s`
Purpose: object-level relocation coverage for common AMDGPU symbol modifiers and section references. Important symbols/configuration: verifies `.rel.text` relocations for `SCRATCH_RSRC_DWORD*`, `@GOTPCREL`, `@gotpcrel32@lo/@hi`, `@rel32@lo/@hi`, a branch to `.text.unlikely`, and `.rel.data` 64-bit relocations including `@rel64`. Dependencies/integration: combines instruction operands, data directives, section switching, globals, and relocation emission. Risks/study notes: useful ABI map for what relocation kinds the MC layer emits from common AMDGPU syntax.
