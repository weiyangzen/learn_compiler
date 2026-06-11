# Research: sources/llvm-project/llvm/test/MC/AMDGPU/vinterp-fake16.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/vinterp-fake16.s`
- Purpose: Tests interpolation instructions on GFX11+ when `-real-true16` is disabled, using “fake16” operand spelling/canonicalization.
- Important symbols/config: Covers `v_interp_p10/p2_f32`, plus f16/f16-rtz variants, with sign bits, `clamp`, and `wait_exp`.
- Dependencies: GFX11/GFX12/GFX13 interpolation encoders, feature flag `-mattr=-real-true16`, and operand printer.
- Integration role: Ensures assembler accepts legacy-style f16-ish syntax and emits correct encodings when true16 register submodes are not enabled.
- Risks: Same mnemonics exist in both fake16 and true16 worlds; operand interpretation/printer behavior can drift with feature-flag handling.
- Study notes: Compare with `vinterp.s` to see how `.l/.h` lane notation only appears under real true16 mode.
