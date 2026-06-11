# Research: sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx942.s

Source group: `group-006897-54ae74d9a7df`
Grouped report: `Docs/researches/groups/group-006897-54ae74d9a7df_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx942.s`
Purpose: feature-gating and alias/canonicalization test for newer MAI/MFMA/SMFMAC instructions on `gfx942`, while explicitly proving they are rejected on `gfx90a`.

Important symbols/configuration: two `RUN:` lines establish dual behavior: successful assembly/encoding on `gfx942` via `FileCheck -check-prefix=GFX942`, and failure on `gfx90a` via `not llvm-mc ... | FileCheck -check-prefix=GFX90A`. The file is organized into “Misc opcodes”, “MFMA opcodes”, “SMFMAC opcodes”, and “SMFMAC aliases”. Key visible extensions are renamed/aliased MFMA spellings such as `v_mfma_f64_4x4x4_4b_f64`, new `neg:[...]` modifiers on some f64 MFMA forms, 2b/4b/16b naming variants, FP8/BF8 MFMA families, and `v_smfmac_*` instructions plus compact alias spellings.

Dependencies: depends on architecture-specific feature predicates in the AMDGPU assembler/parser and on distinct diagnostic text for unsupported GPUs versus unsupported modifiers. It also exercises the mnemonic canonical printer by checking that legacy names like `v_mfma_f64_4x4x4f64` print back as the newer explicit-width spelling.

Integration role: this file is a compatibility boundary test. It documents that `gfx942` adds new instruction families and modifier semantics without retroactively enabling them on `gfx90a`. It also verifies that aliases map onto the same encodings, which matters for frontend assemblers and disassembly stability.

Risks: the test couples three behaviors tightly: acceptance, canonical printed form, and rejection diagnostics on an older GPU. Backend renames or diagnostic wording changes can break many checks at once. Because aliases and canonical spellings coexist, careless table changes could preserve encoding while regressing text output. The duplicated positive checks for both canonical and alias forms are intentional guardrails against that.

Study notes: this file is best read as a delta against `mai-gfx90a.s`. The `GFX90A` negative checks make unsupported-feature boundaries explicit. The `neg:[x,y,z]` cases are especially useful for seeing how new per-source sign-control bits are encoded. SMFMAC sections indicate another MAI-related opcode family with similar operand-shape concerns but distinct mnemonics and encodings.
