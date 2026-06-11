# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s/chunk-48f9c78d4c97-00001-of-00002_research.md` |
| 2 | 262144-266520 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s/chunk-48f9c78d4c97-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-48f9c78d4c97-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s`

**Purpose:** This is an LLVM MC assembler test for AMDGPU `gfx1200` VOP3 DPP16 encodings with `-real-true16` disabled, i.e. the “fake16” mode. It checks both successful encodings and expected diagnostics for invalid operand forms.

**Important configuration:** The `RUN` lines invoke `llvm-mc` with `-triple=amdgcn`, `-mcpu=gfx1200`, and both `+wavefrontsize32` and `+wavefrontsize64`. `FileCheck` prefixes split expected results into `GFX12`, `W32`, `W64`, and corresponding `*-ERR` checks. `not llvm-mc` is intentional because the file includes invalid cases; stderr runs use `--implicit-check-not=error:` so only expected errors are allowed.

**Important tested syntax:** The chunk covers many `_e64_dpp` VOP instructions and aliases, including arithmetic, min/max/median, SAD/MSAD, bit operations, fp8/bf8 conversion, packed conversion, dot2, carry-out forms, and IEEE-style minimum/maximum variants. It exercises DPP controls such as `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.

**Operand coverage:** The cases vary VGPR, SGPR, special registers (`vcc`, `exec`, `ttmp`, `null`, `src_scc`), literals/immediates (`10`, `-1`, `0.5`, `2.0`, `0`), modifiers (`abs`, `neg`, combined `-|...|`), `clamp`, `mul`, `div`, `byte_sel`, and `op_sel`. Wavefront-specific tests verify that carry/condition operands use single SGPR-like operands in W32 and SGPR pairs like `s[12:13]`/`vcc` in W64.

**Dependencies and integration role:** The file depends on `llvm-mc`, `FileCheck`, and AMDGPU MC parser/encoder support. It is part of LLVM’s MC test suite and serves as ABI/binary-tooling regression coverage for emitted instruction bytes and assembler diagnostics on gfx12 DPP16 encodings.

**Risks and study notes:** This is highly encoding-sensitive: small parser, operand-class, or TableGen changes can alter byte sequences or diagnostic selection. The repeated pattern makes it easy to miss one divergent case, especially around W32/W64 carry operands, `op_sel` legality, source modifiers, and alias printing. The provided chunk is partial and ends at `v_max`, so conclusions should be limited to visible cases only.

### Chunk 2: `chunk-48f9c78d4c97-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_dpp16-fake16.s`

This chunk is an LLVM MC assembler encoding test for AMDGPU GFX12 VOP3 DPP16 “fake16” forms. It verifies that specific `v_maximumminimum_f16` and `v_minimummaximum_f16` instruction variants assemble to exact byte encodings under `// GFX12:` FileCheck-style expectations.

Important visible symbols are the two mnemonics:

- `v_maximumminimum_f16`
- `v_minimummaximum_f16`

The cases exercise operand encoding breadth: VGPRs such as `v1`, `v2`, `v255`; SGPRs such as `s2`, `s105`; special registers such as `vcc_hi`, `vcc_lo`, `exec_hi`, `exec_lo`, `src_scc`, `null`, and `ttmp15`; inline literals/immediates such as `2.0`, `-1`, and `0.5`; and source modifiers including negation, absolute value, combined `-|...|`, and `clamp`.

The DPP16 controls under test include `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, and `row_xmask`, along with `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`. The expected byte arrays show that the two mnemonics share most encoding structure but differ in the opcode byte: visible examples use `0x6f` for `v_maximumminimum_f16` and `0x6e` for `v_minimummaximum_f16`.

Dependencies are implicit in LLVM’s AMDGPU MC test infrastructure: the assembler must parse AMDGPU syntax, apply GFX12-specific instruction definitions, encode VOP3/DPP16 fields, and compare output against the `GFX12` check lines. No driver command or RUN line is visible in this chunk.

Integration role: this file guards ABI/binary-tooling behavior for AMDGPU assembly by pinning exact machine-code encodings. It is especially relevant for assembler/disassembler changes, TableGen instruction definitions, operand modifier handling, and DPP control-field encoding.

Risks and edge cases visible here include dense bitfield coverage where small parser or TableGen changes can silently alter encodings; special-register aliases with high encoded values; interaction between source modifiers and DPP controls; and boundary values such as `v255`, `row_shl:15`, `row_xmask:15`, masks `0x0`/`0xf`, and `fi`/`bound_ctrl` combinations. The chunk begins mid-line (`imumminimum_f16...`), so the first visible instruction may be truncated and should not be studied as a complete source line without the previous chunk.

Study notes: compare paired `v_maximumminimum_f16` and `v_minimummaximum_f16` cases side by side; nearly identical operands make opcode-field differences easy to isolate. The later tests are the most useful for understanding how modifiers, special operands, masks, and DPP controls combine into the final 12-byte encoding.
