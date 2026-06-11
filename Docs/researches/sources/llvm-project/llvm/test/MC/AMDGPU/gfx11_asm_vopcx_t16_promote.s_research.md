# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_t16_promote.s

Source group: `group-006802-ec617f9c6f0d`
Grouped report: `Docs/researches/groups/group-006802-ec617f9c6f0d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopcx_t16_promote.s`
- Purpose: positive MC encoding test for real true16 mode. It shows unsuffixed `v_cmpx_*_f16` mnemonics with `.h/.l` operands are promoted to legal `_e64`/`_e64_dpp` encodings.
- Important configuration: `llvm-mc ... -mattr=+wavefrontsize64,+real-true16 -show-encoding`. Output is checked for canonical instruction spelling plus exact bytes.
- Important symbols: `.h` forms print `op_sel:[1,1]`, while `.l` forms omit it. DPP and `quad_perm` variants preserve promotion and add the expected DPP syntax. `v_cmpx_tru_f16` canonicalizes to `v_cmpx_t_f16_e64`, so `tru` is treated as an alias of `t`.
- Dependencies: true16 lane-selection parsing, `op_sel` emission, alias canonicalization, DPP encoding, and stable GFX11 instruction bytes.
- Integration role: validates the assembler’s packed-half lowering path for GFX11 true16 compares, including modifier-bearing forms and alias normalization.
- Risks: especially brittle because it checks both canonical pretty-printing and bytes; any change to alias spelling, default mask printing, or `op_sel` formatting will break it.
- Study notes: this file is the clearest map of how half-lane selection is represented in final syntax: `.h/.h` becomes `op_sel:[1,1]`, `.l/.l` stays unannotated, and promotion still lands on e64 rather than e32.
