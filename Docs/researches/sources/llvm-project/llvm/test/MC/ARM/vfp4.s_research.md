# Research: sources/llvm-project/llvm/test/MC/ARM/vfp4.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vfp4.s`
Purpose: validates VFP4 fused multiply/add/sub encodings across ARM, Thumb, and Thumb-v7EM restrictions. Important configuration is `+neon,+vfp4` versus `-mcpu=cortex-m4`, with `q` register forms additionally requiring `mve.fp` on v7EM. Risk: mixed architecture and feature requirements make matcher precedence important.
