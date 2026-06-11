# Research: sources/llvm-project/llvm/test/MC/AMDGPU/pal.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/pal.s`
Purpose: minimal PAL metadata note emission test using the legacy `.amd_amdgpu_pal_metadata` directive with raw words. Important symbols/configuration: four 32-bit constants are checked both in canonical asm formatting and ELF `SHT_NOTE` contents. Dependencies/integration: complements the YAML/msgpack path with a simpler direct-note path for PAL targets. Risks/study notes: useful as a low-level ABI sanity check; unlike `pal-msgpack.s`, this bypasses schema handling.
