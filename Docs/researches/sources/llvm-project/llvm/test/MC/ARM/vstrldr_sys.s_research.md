# Research: sources/llvm-project/llvm/test/MC/ARM/vstrldr_sys.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vstrldr_sys.s`
Purpose: covers ARMv8.1-M system-register memory transfers for FP status, security FP context (`fpcxts`, `fpcxtns`), and MVE predicate/state (`vpr`, `p0`) with normal, pre-indexed, post-indexed, conditional, and invalid forms across feature combinations. Important dependencies are `+vfp2`, `+mve`, and `+8msecext`. Risk: very broad matcher surface; address-mode legality and feature gating are both tightly asserted.
