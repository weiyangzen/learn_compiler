# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86PostLegalizerCombiner.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86PostLegalizerCombiner.cpp`
- Purpose: implements the X86 post-legalization GlobalISel combiner pass, restricted to combines that preserve legality on generic `MachineInstr`s.
- Important symbols/config: `createCombinerInfo()` sets `AllowIllegalOps=true`, `ShouldLegalizeIllegal=false`, `MaxIterations=1`, `ObserverLvl=SinglePass`, and disables full DCE because legalization already does it. Generated rule machinery is pulled from `X86GenPostLegalizeGICombiner.inc`.
- Core implementation: `X86PostLegalizerCombinerImpl` subclasses `Combiner`, holds `CombinerHelper`, generated rule config, and `X86Subtarget`; `tryCombineAll()` delegates into generated matcher logic.
- Integration role: exposed in both legacy PM (`X86PostLegalizerCombinerLegacy`) and new PM (`X86PostLegalizerCombinerPass`); requires/preserves dominator tree, CSE, and GlobalISel value tracking, and only runs on already-legalized functions that did not fail ISel.
- Risks/study notes: compile-time is explicitly constrained by one-pass iteration, so missed secondary combine opportunities are an intentional tradeoff; correctness depends heavily on generated matcher tables and on the assumption that all transforms remain legal post-legalization.
