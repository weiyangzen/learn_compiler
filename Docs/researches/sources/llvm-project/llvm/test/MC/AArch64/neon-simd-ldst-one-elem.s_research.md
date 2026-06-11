# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-simd-ldst-one-elem.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-simd-ldst-one-elem.s`
Purpose: comprehensive coverage for one-element structured loads/stores and replicated loads: `ld1r/ld2r/ld3r/ld4r`, single-lane `ld1/ld2/ld3/ld4`, matching `st1/st2/st3/st4`, and their post-index forms with either immediate or register writeback. Important symbols are lane syntax `{ v0.b }[9]`, structure-count scaling of immediate post-increments, and repeated use of base-register vs register-offset post-index. Integration role is the main parser/encoder testbed for lane-based AdvSIMD memory operations; risk is only that no negative syntax cases appear. Study note: this file is the best prompt-local reference for the difference between “load one lane” and “load-and-replicate”.
