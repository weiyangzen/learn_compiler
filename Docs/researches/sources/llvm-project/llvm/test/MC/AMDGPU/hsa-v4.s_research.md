# Research: sources/llvm-project/llvm/test/MC/AMDGPU/hsa-v4.s

Source group: `group-006895-0f6d8cbc5308`
Grouped report: `Docs/researches/groups/group-006895-0f6d8cbc5308_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/hsa-v4.s`
- Purpose: broad positive HSA code object v4 test for `gfx904:xnack+`.
- Important symbols/config: kernels `minimal`, `complete`, `special_sgpr`, `disabled_user_sgpr`; full directive set includes user/system SGPR toggles, reserve bits, rounding/denorm flags, exceptions, builtin `.amdgcn.next_free_*`, and metadata.
- Dependencies: descriptor encoder, ELF relocations/symbols, metadata printer, and builtin assembler state tracking.
- Integration role: baseline v4 ABI test for GFX9 with xnack, including SGPR granulation effects from reserved flat scratch/xnack/vcc.
- Risks/study notes: `special_sgpr` comment explains why same `next_free_sgpr` can encode differently once extra reserved SGPRs are counted.
