# Research: sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx908.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/xdl-insts-gfx908.s`
- Purpose/config: large positive matrix for `gfx908`, `gfx90a`, and `gfx942` covering XDL dot-product and packed-FMAC instructions in E32, DPP, and E64 forms.
- Key coverage/integration/risk: spans `v_dot2c_*`, `v_dot4c_*`, `v_dot8c_*`, and `v_pk_fmac_f16` with DPP permutations, wave/row transforms, inline constants, special scalar sources (`src_scc`, `src_execz`, `flat_scratch_*`), modifiers, and output modifiers; this is a dense binary-encoding regression surface with many default-mask canonicalizations.
