# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop1-fake16.s

Source group: `group-006829-cded5098dd2f`
Grouped report: `Docs/researches/groups/group-006829-cded5098dd2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3_from_vop1-fake16.s`
Purpose: positive encoding test for GFX12 VOP3 encodings derived from VOP1-style instructions when `-real-true16` is disabled. It verifies that many unary ops assemble into their `_e64` VOP3 forms and that aliases, modifiers, immediate encodings, and special register classes are all accepted with the expected byte sequence.

Important symbols/configuration: the single `RUN:` line uses `llvm-mc -show-encoding` with `-mcpu=gfx1200 -mattr=+wavefrontsize32,-real-true16`; `FileCheck` validates the disassembly spelling and raw encoding bytes. The file covers a wide instruction surface:
- Scalar-width variants: `f16`, `f32`, `f64`, integer, FP8/BF8, packed conversions, and lane-relative moves.
- Source forms: inline literals (`-1`, `0.5`, hex immediates), SGPRs (`s1`, `s105`, `s[2:3]`), VGPRs (`v1`, `v[1:2]`), special regs (`exec[_hi/_lo]`, `vcc[_hi/_lo]`, `m0`, `null`, `src_scc`, `ttmp*`).
- Modifiers/fields: `clamp`, `mul:2`, `mul:4`, `div:2`, `-|...|`, `byte_sel`, and `op_sel`.
- Alias normalization: several source mnemonics intentionally re-check canonical spellings in output, e.g. `v_cvt_flr_i32_f32_e64` -> `v_cvt_floor_i32_f32_e64`, `v_cvt_rpi_i32_f32_e64` -> `v_cvt_nearest_i32_f32_e64`, `v_ffbh_*`/`v_ffbl_*` -> `v_cls`/`v_clz`/`v_ctz`.

Dependencies/integration role: this is an MC-layer ABI-adjacent test for the AMDGPU backend’s assembler tables, operand-class handling, inline-literal encoding, modifier bits, alias resolution, and pretty-printer canonicalization. It is especially important for GFX12 because these are “from_vop1” cases forced into VOP3 encodings, including fake-16 behavior gated by `-real-true16`.

Risks: the file is extremely broad and repetitive, so opcode-table changes, alias policy changes, or special-register renumbering can trigger large diffs. Because it validates exact bytes, even benign encoding-layout refactors will fail loudly. Its size also makes gaps hard to spot; coverage is pattern-heavy rather than exhaustively documented.

Study notes: useful motifs are consistent across the file. For 32-bit unary ops, the first dword changes with opcode while operand-class bits and modifier fields occupy stable positions in later bytes. 64-bit source operands use paired register syntax and canonical composite special regs (`exec`, `vcc`, `s[104:105]`, `ttmp[14:15]`). FP8/BF8 tests isolate selector fields (`byte_sel`, `op_sel`) from core opcode changes, making this file a good map of how GFX12 packs subword-selection metadata into VOP3 encodings.
