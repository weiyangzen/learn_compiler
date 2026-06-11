# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86PreLegalizerCombiner.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86PreLegalizerCombiner.cpp`
- Purpose: implements the X86 pre-legalization GlobalISel combiner, intended for generic-MI simplifications before legalization.
- Important symbols/config: `createCombinerInfo()` also permits illegal ops, but unlike the post-legalizer pass it enables full DCE because pre-legalized IR may still contain dead instructions. Generated rules come from `X86GenPreLegalizeGICombiner.inc`.
- Core implementation: `X86PreLegalizerCombinerImpl` mirrors the post-legalizer structure, but `CombinerHelper` is created with `IsPreLegalize=true`.
- Integration role: available in legacy and new pass managers; depends on `TargetPassConfig`, dominator tree, CSE, and GISel value tracking; optimization enablement is gated by codegen opt level and, in the legacy pass, `skipFunction(F)`.
- Risks/study notes: the new-PM `run()` ignores the boolean result of `Impl.combineMachineInstrs()` and always returns preserved analyses, unlike the post-legalizer pass; that is likely intentional but worth checking if analysis invalidation issues appear.
