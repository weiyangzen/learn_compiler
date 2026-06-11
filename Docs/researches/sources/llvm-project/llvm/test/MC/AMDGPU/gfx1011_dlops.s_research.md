# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1011_dlops.s

Source group: `group-006756-34e2d4c87008`
Grouped report: `Docs/researches/groups/group-006756-34e2d4c87008_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1011_dlops.s`
- Purpose: positive test for dot-product/DLOPS instructions on `gfx1011`, `gfx1012`, and `gfx1030`-`gfx1036`.
- Important symbols/config: the file checks `v_dot2_*`, `v_dot4_*`, `v_dot8_*`, and accumulator-style `v_dot2c_*` / `v_dot4c_*`, including DPP8 and classic DPP forms with optional `fi:1`.
- Integration/risk/study notes: this file ties together three dimensions of support: instruction availability, DPP lowering, and `fi` bit handling. It is a concise map of which dot-product families survive across early RDNA subtargets, but it does not probe illegal modifier combinations.
