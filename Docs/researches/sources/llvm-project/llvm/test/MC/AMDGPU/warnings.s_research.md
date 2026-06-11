# Research: sources/llvm-project/llvm/test/MC/AMDGPU/warnings.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/warnings.s`
- Purpose/config: warning-only regression for `v_floor_f64` with a non-exact 64-bit literal on `gfx900`.
- Key coverage/integration/risk: verifies the assembler warns that the literal cannot be encoded exactly and that low 32 bits will be zeroed; important for diagnostics quality around lossy immediate encoding.
