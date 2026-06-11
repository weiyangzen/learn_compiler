# Research: sources/llvm-project/llvm/test/MC/ARM/neon-v8.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-v8.s`
Purpose: ARMv8-only NEON/VFP MC test for newer floating-point min/max and rounding/conversion instructions such as `vmaxnm`, `vminnm`, `vcvta/m/n/p`, and `vrint*`. Important symbols/config: `RUN` switches to `-triple armv8 -mattr=+neon`; checks also validate alias spellings like `vrintn.f32.f32` printing canonically as `vrintn.f32`. Dependencies/integration: gates on ARMv8 feature availability and newer encoding tables distinct from baseline ARMv7/Cortex-A8 tests. Risks/study notes: this file is primarily about architectural extension coverage and alias normalization; it does not include failure cases for pre-v8 targets.
