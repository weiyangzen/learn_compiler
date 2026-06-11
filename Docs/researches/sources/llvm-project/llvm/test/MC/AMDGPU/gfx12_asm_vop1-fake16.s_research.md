# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1-fake16.s

Source group: `group-006819-90c1122047ac`
Grouped report: `Docs/researches/groups/group-006819-90c1122047ac_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop1-fake16.s`
- Purpose: exhaustive MC test for GFX12 VOP1 `e32` instructions when `-real-true16` is disabled, so 16-bit-looking operands are treated through the “fake16” path. It checks both assembly and disassembly behavior.
- Configuration: four `RUN` lines cover wave32 and wave64, plus round-trip disassembly via `%extract-encodings`. `FileCheck` uses `GFX12-ASM` and `GFX12-DIS` prefixes to catch assembler/disassembler differences.
- Important symbols/features covered: a very large operand matrix for unary VOP1 ops such as `v_bfrev_b32`, `v_ceil_*`, `v_cos_*`, `v_cvt_*`, `v_floor_*`, `v_fract_*`, `v_frexp_*`, `v_log_*`, `v_mov*`, `v_not_*`, `v_rcp_*`, `v_rsq_*`, `v_sin_*`, `v_sqrt_*`, `v_trunc_*`, plus lane/pipe ops like `v_readfirstlane_b32`, `v_pipeflush`, `v_nop`.
- Operand-space coverage: tests immediates, float literals, half-like literals (`0xfe0b`), SGPRs, VGPRs, special registers (`exec_lo`, `exec_hi`, `vcc_lo`, `vcc_hi`, `m0`, `src_scc`, `ttmp15`, `null`), and 64-bit source forms (`exec`, `vcc`, `s[2:3]`, `v[1:2]`).
- Integration role: this is a parser/printer contract test for constant folding and operand decoding in GFX12 VOP1. The disassembly checks are important because some fake16 inputs assemble from user-friendly syntax but disassemble canonically as raw half literals like `0x3800`.
- Risks and notable behavior: several `GFX12-ASM` vs `GFX12-DIS` pairs show non-idempotent textual syntax for fake16 immediates, especially when `0.5` is re-rendered as a raw half-bit pattern. That is expected here, but it is a risk area for tooling that compares assembly text rather than encodings.
- Study notes: this file is best read as a source-operand taxonomy rather than instruction-by-instruction logic. The main value is understanding which operand classes each VOP1 opcode accepts under GFX12 fake16 mode and how LLVM canonicalizes them on disassembly.
