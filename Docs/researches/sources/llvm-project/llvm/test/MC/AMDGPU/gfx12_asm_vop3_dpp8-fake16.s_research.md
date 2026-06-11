# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp8-fake16.s

Source group: `group-006828-fa8e6e741d2b`
Grouped report: `Docs/researches/groups/group-006828-fa8e6e741d2b_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp8-fake16.s`
This is an LLVM MC regression test for `gfx1200` AMDGPU assembly encoding of VOP3+DPP8 instructions when `-real-true16` is disabled. The `RUN:` lines drive `llvm-mc` in failure mode (`not llvm-mc`) for both `+wavefrontsize32` and `+wavefrontsize64`, then use `FileCheck` to verify exact emitted encodings and expected operand-validation errors.

Important visible configuration:
- Targeting `-triple=amdgcn -mcpu=gfx1200`.
- Feature toggles: `+wavefrontsize32` / `+wavefrontsize64`, always with `-real-true16`.
- Check namespaces split behavior into `GFX12`, `W32`, `W64`, and error-only prefixes like `W32-ERR`.
- The file stresses operand forms across many opcodes: VGPR/SGPR/immediate sources, special registers (`vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `ttmp15`, `src_scc`, `null`), source modifiers (`-`, `| |`), `fi:0/1`, `clamp`, `mul:2/4`, `div:2`, `byte_sel`, `op_sel`, and varied `dpp8:[...]` lane maps.

Dependencies and integration role:
- Depends on the LLVM AMDGPU assembler/parser/encoder and `FileCheck`.
- Serves as ABI/binary-tooling coverage because it locks down exact instruction bytes for many gfx12 VOP3 DPP8 forms.
- Also checks parser legality rules that depend on wavefront size, especially carry-out instructions like `v_add_co_u32_e64_dpp`, `v_sub_co_u32_e64_dpp`, `v_subrev_co_u32_e64_dpp`, and conditional mask forms where W32 accepts scalar single-lane carry operands while W64 requires register pairs like `s[12:13]` or `vcc`.

Risks and likely failure surfaces:
- Extremely large golden file: brittle to intentional encoding refactors and tedious to update safely.
- Heavy repetition gives broad coverage, but gaps can still hide if an entire operand class is copied with the same mistaken expectation.
- Coverage is assembler-centric; it validates printed encodings and some alias normalization, but not broader execution semantics.
- Fake16 mode is explicitly under test, so regressions may appear only when `-real-true16` is off.
- `op_sel` legality is partly negative-tested (`v_dot2_*` rejects one form), which is important because these rules are easy to loosen accidentally.

Study notes:
- The file is organized by opcode families rather than by a smaller orthogonal matrix; treat it as an encoding catalog.
- Many checks show the same opcode under source substitutions, which makes it useful for identifying which byte fields encode operand kind vs modifier bits.
- The `v_cvt_sr_*` lines also verify alias pretty-printing back to `_e64_dpp` forms with `byte_sel`.
- The W32/W64 sections are the clearest place to study operand-shape rules tied to wavefront size.
