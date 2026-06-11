# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopp_alias.s

Source group: `group-006856-06a0f3a9d27d`
Grouped report: `Docs/researches/groups/group-006856-06a0f3a9d27d_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sopp_alias.s`
Purpose: alias regression for `SOPP` wait syntax.

Important symbols/configuration: `s_waitcnt_depctr` is verified as an alias of `s_wait_alu`, including both raw immediates and decoded `depctr_*` field spellings.

Dependencies/integration role: depends on alias mapping plus the same `depctr` printer/parser used by `s_wait_alu`. It protects compatibility with older or alternative mnemonic spelling.

Risks/study notes: this only covers the alias surface; the underlying field semantics are really exercised by the main `sopp` file.
