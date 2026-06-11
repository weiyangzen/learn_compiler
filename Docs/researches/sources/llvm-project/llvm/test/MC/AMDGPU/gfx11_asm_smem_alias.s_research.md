# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_smem_alias.s

Source group: `group-006768-65ed762be8ae`
Grouped report: `Docs/researches/groups/group-006768-65ed762be8ae_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_smem_alias.s`
- Purpose: alias normalization test for SMEM mnemonic spellings on GFX11.
- Important symbols/configuration: `llvm-mc -show-encoding` plus `FileCheck` verifies that `*_dword*` aliases print canonical `*_b32/b64/b128/b256/b512` mnemonics with the same encoding.
- Coverage: both `s_load_*` and `s_buffer_load_*` families are covered for scalar, x2, x4, x8, and x16 widths.
- Dependencies/integration role: guards assembler/parser alias tables and canonical printer behavior, which matters for round-tripping assembly text and stable test output.
- Risks: small file, but alias/canonical spelling changes will intentionally break it.
- Study notes: the mapping is direct width renaming, not semantic transformation; this file pairs naturally with `gfx11_asm_smem.s`.
