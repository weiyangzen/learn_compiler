# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_wmma_w64.s

Source group: `group-006854-9ab0ba5175f0`
Grouped report: `Docs/researches/groups/group-006854-9ab0ba5175f0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_wmma_w64.s`
- Purpose: exhaustive `llvm-mc` assembler test for GFX12 wave64 matrix instructions, covering both accepted encodings and rejected operand/modifier combinations.
- Configuration: both RUN lines pin `-triple=amdgcn -mcpu=gfx1200 -mattr=+wavefrontsize64`; one checks emitted encodings, the other checks diagnostics with `not llvm-mc`.
- Important symbols: `v_wmma_*` and `v_swmmac_*` families across `f16`, `bf16`, `fp8`, `bf8`, `iu8`, `iu4`, plus modifiers such as `clamp`, `neg_lo`, `neg_hi`, and `index_key`.
- Visible operand rules: many floating WMMA forms reject `clamp` and all `op_sel*` modifiers; integer WMMA forms may allow `clamp`; some forms allow literal accumulators like `1`/`1.0` only in the final operand; scalar registers are generally rejected where VGPR tuples are required.
- Integration role: locks down AMDGPU MC parser behavior and exact instruction encodings for newly added GFX12 matrix opcodes, which is ABI/tooling relevant for assembler, disassembler, and codegen validation.
- Risks: the file is highly repetitive and diagnostic-string-sensitive; constraint coverage is encoded implicitly by examples, so future maintainers need to infer legality from many near-duplicate cases.
