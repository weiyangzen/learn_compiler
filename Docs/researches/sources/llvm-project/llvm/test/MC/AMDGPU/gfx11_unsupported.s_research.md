# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported.s

Source group: `group-006803-c1bcabf6bbeb`
Grouped report: `Docs/researches/groups/group-006803-c1bcabf6bbeb_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_unsupported.s`
Purpose: large negative coverage file for instructions or instruction classes that the GFX1100 assembler must reject as unsupported.

Important symbols/configuration: two RUN lines cover both wave32 and wave64. Most checks are `error: instruction not supported on this GPU (gfx1100): ...`. The file spans many subsystems: buffer/flat/global atomics, DS/LDS instructions, image ops, scalar floating-point ALU, scratch/scalar memory ops, DPP/SDWA-legacy spellings, old VOP/VOPC forms, MFMA/SMFMAC matrix ops, packed/legacy math, and miscellaneous cache/control instructions.

Dependencies/integration role: this is a backend capability blacklist for MC. It protects the GFX11 feature tables and alias resolution logic from accidentally accepting older or non-GFX1100 instructions.

Risks: huge surface area and many alias spellings make it easy for tablegen or parser changes to unintentionally admit a forbidden mnemonic. Some checks target canonicalized names, so even alias-normalization changes matter.

Study notes: useful for understanding architectural pruning on gfx1100. The file distinguishes “unsupported instruction” from other failure classes used elsewhere, which helps map whether rejection comes from feature gating versus operand parsing.
