# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_4_generic_unsupported.s

Source group: `group-006887-718ff2702680`
Grouped report: `Docs/researches/groups/group-006887-718ff2702680_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_4_generic_unsupported.s`
- Purpose: confirms that `gfx9-4-generic` does not expose newer BF8/FP8/MFMA/SMFMAC instructions even when wavefront size attributes vary.
- Important symbols/configuration: two negative `RUN` lines differ only by `-mattr=+wavefrontsize32` vs `+wavefrontsize64`; all checks use a single `CHECK` prefix for unsupported-instruction diagnostics.
- Dependencies/integration: validates GPU feature modeling, especially that generic target aliases do not accidentally inherit specific `gfx94x/gfx95x` instruction sets.
- Risks/study notes: valuable compatibility fence; if target-feature composition changes, this file catches accidental ISA widening before it leaks into generic codegen expectations.
