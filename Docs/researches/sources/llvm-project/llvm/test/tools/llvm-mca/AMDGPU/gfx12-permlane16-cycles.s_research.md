# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx12-permlane16-cycles.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/gfx12-permlane16-cycles.s`

- Purpose: GFX12 timing test for a mixed sequence involving `v_permlane16_swap_b32`, `v_maximum3_f32`, `v_pk_add_f32`, `s_set_vgpr_msb`, and `ds_load_tr8_b64`.
- Important symbols: repeated `s_set_vgpr_msb` controls scalar VGPR MSB state between vector ops; `ds_load_tr8_b64` is the lone memory op; `v_permlane16_swap_b32_e32` is notable for `RThroughput 2.00`.
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx1250 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: validates cycle accounting for newer GFX12 instructions and pseudo-state-manipulation ops, including how scalar setup interleaves with vector execution.
- Risks: the test depends on exact printed operand normalization, stripping comments like `/*v792*/` from the checked mnemonic. The semantics of `s_set_vgpr_msb` are external to the file, so only timing/resource behavior is covered here.
- Study notes: `ds_load_tr8_b64` dominates latency (`20`) and is the only `HWLGKM` consumer. `s_set_vgpr_msb` consumes `HWSALU` plus `HWRC`, which makes it relevant to scheduling even though it is scalar control state.
