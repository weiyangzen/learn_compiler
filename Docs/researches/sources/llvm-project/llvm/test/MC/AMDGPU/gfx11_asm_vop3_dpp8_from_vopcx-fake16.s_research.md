# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vopcx-fake16.s

Source group: `group-006786-9af78fed66a7`
Grouped report: `Docs/researches/groups/group-006786-9af78fed66a7_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp8_from_vopcx-fake16.s`
- Purpose: encoding/disassembly regression test for GFX11 `v_cmpx_*_e64_dpp` instructions when `-real-true16` is active, i.e. the fake16 parsing mode for VOPCX compare instructions.
- Key configuration:
  - `RUN` lines use plain `llvm-mc` for both `+wavefrontsize32` and `+wavefrontsize64`; unlike the previous file, there are no expected failures here.
  - Both runs use `-real-true16`, so half-lane `.l/.h` syntax is absent; operands are plain vector registers such as `v1`, `v2`, `v255`.
  - All checks use the shared `GFX11` prefix because wave size does not change legality in this test set.
- Important symbols and cases:
  - Covers `v_cmpx_*_e64_dpp` compare-and-exec-mask forms for the same broad opcode families as the VOPC file: `class`, `eq`, `f`, `ge`, `gt`, `le`, `lg`, `lt`, `ne`, `neq`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, `o`, `t`/`tru`, `u`, across float and integer widths.
  - The implicit result destination is the `cmpx` exec-mask side effect, so operand focus is on sources and modifiers rather than SGPR destination class legality.
  - Modifier coverage includes abs/neg combinations, `clamp`, DPP8 lane tables, and `fi:0/1`.
  - Alias behavior is again validated: `v_cmpx_tru_*` is printed back as canonical `v_cmpx_t_*`.
- Dependencies and integration role:
  - Depends on LLVM’s AMDGPU MC parser, encoder, and disassembler plus `FileCheck`.
  - Complements the `from_vopc` file by validating the VOPCX-derived instruction family under the alternate fake16 mode, ensuring frontend syntax and backend bytes remain stable.
- Risks:
  - Since the test is encoding-only and always expected to pass, it will not catch wave-size-specific destination validation bugs.
  - Fake16 mode is configuration-sensitive; parser changes around `real-true16` vs `fake16` can silently shift accepted syntax or canonical disassembly.
  - Alias and modifier printing are repeated heavily, so formatting churn can cause large diffs.
- Study notes:
  - Compare this file against the real-true16 VOPC file to see the mode split: fake16 uses plain `vN` operands, while real-true16 exercises `.l/.h` and `op_sel`.
  - `cmpx` here is primarily about opcode/encoding coverage and canonical printing, not destination-shape validation.
