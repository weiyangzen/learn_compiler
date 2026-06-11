# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_sdwa.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_unsupported_sdwa.s`
Negative test for gfx10 SDWA rejection on a targeted set of ops (`_sdwa` forms with `dst_sel`, `dst_unused`, `src*_sel`). It integrates as format-gating coverage for the AMDGPU MC parser/encoder and is most useful for studying how SDWA syntax is parsed even when backend support is intentionally absent.
