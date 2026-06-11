# Research: sources/llvm-project/llvm/test/MC/ARM/fixup-per-fragment.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fixup-per-fragment.s`
Purpose: ensures relaxation uses the fragment’s subtarget, not the file-global/default subtarget. Important directives are `.thumb`, later `.arch armv4t`, and two `ldr r0,=...` pseudo-ops separated by `.space 1024`; the first may relax to `ldr.w`, the second must not. Integration role is literal-pool relaxation under changing architecture features; risk is fragment-local feature tracking bugs yielding wrong instruction selection or missed range errors.
