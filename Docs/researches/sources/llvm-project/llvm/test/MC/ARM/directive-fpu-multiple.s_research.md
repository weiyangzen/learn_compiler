# Research: sources/llvm-project/llvm/test/MC/ARM/directive-fpu-multiple.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-fpu-multiple.s`
Purpose: checks that multiple `.fpu` directives are all accepted and that the last one wins for `.ARM.attributes`. Important config is the long sequence of valid FPU names ending with `.fpu vfpv4`; integration is directive overwrite semantics plus accepted spelling set; risk is that only the final attribute is asserted.
