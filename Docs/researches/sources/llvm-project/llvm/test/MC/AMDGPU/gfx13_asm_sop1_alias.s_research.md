# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop1_alias.s

Source group: `group-006854-9ab0ba5175f0`
Grouped report: `Docs/researches/groups/group-006854-9ab0ba5175f0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx13_asm_sop1_alias.s`
- Purpose: alias normalization test for GFX13 SOP1 mnemonics.
- Configuration: `llvm-mc -triple=amdgcn -mcpu=gfx1310 -show-encoding` with checks against canonical instruction names.
- Important symbols: legacy/alternate spellings like `s_ff1_*`, `s_flbit_*`, `s_getpc_b64`, `s_setpc_b64`, `s_swappc_b64`, `s_rfe_b64`, and `s_andn*/s_orn*` saveexec/wrexec forms.
- Integration role: ensures the assembler accepts compatibility spellings while canonicalizing them to the newer SOP1 names and encodings used elsewhere in LLVM.
- Dependencies: AMDGPU alias tables in the MC parser/printer; unlike the main SOP1 file, this one checks only assembly-side alias resolution, not round-trip disassembly.
- Risks and study notes: aliases do not preserve surface syntax on output, so consumers should expect canonical mnemonics in diagnostics/disassembly; this file is a compact cheat sheet for mapping older AMDGPU spellings to current names.
