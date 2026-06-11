# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_smem.s

Source group: `group-006813-6a24d0982314`
Grouped report: `Docs/researches/groups/group-006813-6a24d0982314_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_smem.s`
- Purpose: very large positive encoding suite for GFX12 SMEM instructions, run on both `gfx1200` and `gfx1250`.
- Important symbols/config: covers `s_load_*`, `s_buffer_load_*`, prefetch/probe/cache ops, scalar-offset sources (`imm`, SGPRs, `m0`, `vcc_lo/hi`), `null` destinations for some loads, and extensive `th:`/`scope:` encoding combinations. Also checks numeric and symbolic scope spellings.
- Dependencies/integration: central regression suite for SMEM parser/encoder/policy bits across plain loads, buffer loads, ATC probe, prefetch, and cache-control instructions. The duplicated `gfx1200`/`gfx1250` RUN lines imply shared behavior across both subtargets.
- Risks: extremely brittle to encoding-table changes and policy-bit reshuffles; because the file is exhaustive, maintenance cost is high and localized failures can be noisy.
- Study notes: this is the local reference for GFX12 SMEM operand legality and policy encoding. It also shows which operands can legally be `null`, which special SGPR names are accepted as offsets, and how `TH_*`/`SCOPE_*` map into opcode fields.
