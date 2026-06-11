# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-convert-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-convert-encoding.s`
Thumb-2 conversion test like the prior file, but with `-mcpu=cortex-a9` and extra FP16 conversions `vcvt.f32.f16` / `vcvt.f16.f32`. Key coverage is int<->float, fixed-point immediate conversions, and half-precision support gating on target/cpu capabilities. Its integration role is stronger than the misnamed `cmp` file because it clearly extends the convert matrix into FP16 territory.
