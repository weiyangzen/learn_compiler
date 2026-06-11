# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_valu_lit64.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_valu_lit64.s`
Purpose: regression for GFX13 VALU instructions that accept 64-bit literals, especially in `e32` forms and compare instructions.

Important symbols/configuration: tests unary f64 ops (`v_ceil_f64`, `v_floor_f64`, `v_rcp_f64`, etc.), binary f64 ops (`v_add_f64`, `v_mul_f64`, `v_max_num_f64`, `v_min_num_f64`), and extensive `v_cmp*`/`v_cmpx*` coverage for f64/i64/u64 with literal first operands. It exercises true 64-bit literal payloads, doubles that print as bit patterns, inlineable constants (`0.15915494309189532`, `-4.0`, `2.0`, `0`), and the special `lit64(...)` syntax to force non-shortened 64-bit literal interpretation.

Dependencies/integration role: depends on VALU literal encoding rules, inline-literal selection, and printer disambiguation logic. The comments explicitly document hardware behavior when a 64-bit semantic value is representable via the 32-bit literal slot.

Risks/study notes: the key subtlety is canonicalization between raw 64-bit literals, 32-bit-extensible literals, and inline literals. `lit64(...)` exists precisely to avoid ambiguity with legacy short hex syntax; that is the main study point if debugging parser/printer mismatches.
