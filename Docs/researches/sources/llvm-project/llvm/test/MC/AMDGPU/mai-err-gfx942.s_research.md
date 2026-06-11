# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai-err-gfx942.s

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-err-gfx942.s`
Targeted negative test for matrix/AI instructions on `gfx942`. It verifies unsupported MFMA/BF16/I8 variants, rejects unsupported modifiers like `neg` and `blgp`, and checks overlap validation such as “source 2 operand must not partially overlap with dst.” Dependencies are `not llvm-mc` and `GFX942` diagnostics. Its role is narrow but important: it guards feature gating and operand-rule differences for a specific matrix-capable GPU generation.
