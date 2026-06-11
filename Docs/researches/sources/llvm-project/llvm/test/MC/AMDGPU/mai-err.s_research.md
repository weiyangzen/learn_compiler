# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai-err.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-err.s`
Broad negative suite for MAI/MFMA and accumulator-VGPR instructions across `gfx908` and `gfx900`. It checks operand class validation for `v_accvgpr_read_b32` / `v_accvgpr_write_b32`, disallows inline constants in MFMA accumulator operands, validates destination/source register bank expectations (`a[...]` vs `v[...]`), exercises optional MFMA modifiers (`cbsz`, `abid`, `blgp`), and enforces non-overlap rules. Dependencies are dual `not llvm-mc` runs with `GFX908` and `GFX900` prefixes. Integration role: this is a defensive compatibility net for the AMDGPU matrix instruction parser; the risk is mainly maintenance burden because the file enumerates many opcode variants individually rather than abstracting shared constraints.
