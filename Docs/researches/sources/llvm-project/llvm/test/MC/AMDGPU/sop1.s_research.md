# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sop1.s

Source group: `group-006899-af274a5bde2f`
Grouped report: `Docs/researches/groups/group-006899-af274a5bde2f_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sop1.s`
Purpose: extensive SOP1 encoding and availability coverage across SICI, GFX89/GFX9, and GFX10. Important symbols/configuration: covers moves, conditional moves, bit ops, bit counts, PC/saveexec family, `s_cbranch_join`, `s_set_gpr_idx_idx`, and newer GFX9/GFX10 instructions like `s_andn1_saveexec_b64`, `s_andn1_wrexec_b64`, and `s_bitreplicate_b64_b32`; also tests GFX10-only `null`. Dependencies/integration: central parser/encoder regression file for scalar unary instructions and generation-specific opcode numbering. Risks/study notes: particularly valuable for studying mnemonic availability drift across generations and literal handling in SOP1 forms.
