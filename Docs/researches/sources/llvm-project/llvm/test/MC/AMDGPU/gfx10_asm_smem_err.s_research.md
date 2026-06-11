# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_smem_err.s

Source group: `group-006758-52cb33de3fa9`
Grouped report: `Docs/researches/groups/group-006758-52cb33de3fa9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_smem_err.s`
- Purpose: negative MC test for illegal GFX10 SMEM operands, centered on rejecting `null` as a buffer/base descriptor in scalar-buffer instructions.
- Configuration: `not llvm-mc -triple=amdgcn -mcpu=gfx1010 %s -filetype=null` with `FileCheck` on stderr and `--implicit-check-not=error:` to ensure each case emits the expected single diagnostic.
- Important symbols/patterns:
  - Failing families include `s_atc_probe_buffer`, `s_buffer_atomic_*`, `s_buffer_load_*`, and `s_buffer_store_*`.
  - Each case uses `null` where a descriptor range like `s[4:7]` should appear.
  - Expected failure text is uniformly `error: invalid operand for instruction`, with checked source columns.
- Dependencies: assembler diagnostic paths in `llvm-mc` and `FileCheck` matching.
- Integration role: guards operand validation for scalar-buffer forms so illegal null descriptors are rejected consistently across load/store/atomic/probe instruction families.
- Risks:
  - Column-sensitive diagnostics are fragile under formatting/parser changes.
  - The file validates rejection, but not whether the diagnostic is the most helpful one.
  - Visible coverage is focused on one invalid-operand class and does not explore range/alignment/width mismatches.
- Study notes:
  - This file pairs directly with the SMEM positive file: positive cases prove where `null` is accepted as an offset-like operand, while this file proves it is not accepted as a buffer descriptor.
  - The repeated pattern is useful for identifying which operand slot LLVM classifies as the descriptor-bearing operand.
